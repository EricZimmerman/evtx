# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

- **`evtx`**: a `netstandard2.0` NuGet library (package id `evtx`) that parses Windows event logs (MS-EVEN6).
- **`EvtxECmd`**: the command line tool (`net472;net10.0`) that uses it. Its CSV, JSON and XML output is what people compare and script against, so keep column order and formats stable.
- **`evtx/Maps`**: the YAML maps (`Channel_Provider_EventID.map`) that EvtxECmd uses to fill PayloadData1-6 and the other columns. `--sync` downloads them from this repo's master branch. `.github/skills/evtxecmd-maps` describes how to write them, and `verify.yml` runs yamllint on them.

Input may be corrupt or hostile.

## Commands

The SDK is pinned in `global.json` (.NET 10). The library uses `LangVersion 10`. Tests target `net10.0` and use NUnit 5 + FluentAssertions 7 (pinned to `[7.2.2,8.0.0)`, since 8.x requires a commercial license).

```bash
dotnet build -c Release                                          # builds evtx.slnx (EvtxECmd for net472 and net10.0)
dotnet test -c Release                                           # CI; CorpusTests is [Explicit] and skipped
dotnet test -c Release --filter "FullyQualifiedName~CorpusTests" # every .evtx in ../Corpus/EventLogs (or EVTX_CORPUS), slow
dotnet test --filter "FullyQualifiedName~BinXmlTests"            # one fixture
dotnet pack -c Release                                           # only the library is packable
```

## Format and parser

- **File**: a 4 KB header (`ElfFile`, chunk count, flags, CRC of 0x00-0x77), then 64 KB chunks. `EventLog` reads the chunks and parses them in parallel batches (each chunk has its own string and template tables). `GetEventRecords` yields the records in file order. A chunk without the `ElfChnk` signature is skipped, and a short last chunk is padded with zeros.
- **Chunk** (`ChunkInfo`): a 512 byte header, then records up to the free space offset, or to the end of the chunk when that offset is bad. Parsing stops after the record whose number is the header's last record id; everything after it is slack. A missing signature or a bad size no longer stops the walk (2026.11.1, as Rust's evtx now does): `NextLiveRecord` goes on at the next record whose size copy matches, that ends in the live area, starts by the header's last record offset and has a number in the header's range; the damaged spot is an error. The corpus is unchanged; two samples gain 31 and 114 records (301 and 449, Rust's counts), so `AfterError` (--rr) is now rare. The header CRC covers 0x00-0x77 and 0x80-0x1FF; `DataCrc` covers the records. Both are only reported, never enforced.
- **Record**: `**\0\0`, size, record number, FILETIME, BinXml, then the size again. A record whose size does not fit stops the chunk. A record that throws goes to `ErrorRecords` (keyed by record number), and parsing continues with the next one.
- **Left out, but told** (#284): chunks whose signature is damaged are counted in `EventLog.DamagedChunks` (all-zero, unused chunks are not) and give one warning in EvtxECmd's summary, not an error (Eric). A record the file ends inside goes to `ErrorRecords`; it is only kept when its System time was read in full.
- **Recovered records** (`--rr`, `EventLog.RecoverRecords`, Issues #268): after the walk, `ChunkInfo.Recover` scans the rest of the chunk (from where the walk stopped), or a whole chunk whose header says it is empty (first record id -1: a cleared log keeps the first chunk's old records), for a record signature with a size that fits and the same size in its last 4 bytes. A candidate is parsed with its own `BinXmlParser` (own name and template caches, so the live records never change) in `Strict` mode: every name's NUL and stored hash (low 16 bits of hash * 65599 + c) must match, the template instance id must be the first 4 bytes of the definition's GUID, and every substitution the template uses must have a value of its type family (all integers one family, both strings one, arrays as their element; NullType always fits). On the corpus (1.49M live records) these checks reject no live record; without them, overwritten templates and names rendered garbage (Rust's `--recover-records` renders such records with the wrong template; it was checked against upstream master 5d0a82b: every difference was a wrong template, an empty `<Event>`, or a record Rust walks to as live). `EventRecord.Recovered`: `Slack`, `ClearedChunk`, or `AfterError` (in the live area after a record that stopped the walk). Recovered records come after the live ones; one whose content key (record number, time, EventRecordID, event id, provider, channel, computer, payload JSON; FNV-1a, computed in the parallel chunk parse) equals a live record's is left out (`RecoveredDuplicatesOfLive`), as are copies of another recovered record (`RecoveredDuplicates`); `RecoveryFailures` counts candidates that failed. EvtxECmd adds the `Recovered` column last only with `--rr`; without it every output is byte identical to 2026.10 (checked on the corpus).
- **Hidden records** (DanderSpritz's eventlogedit grows a record over the one it deletes): `ExtraDataOffset` is a `**` within 16 bytes after the BinXml ends (the old heuristic, kept for the CSV column). If a whole record with a different number is there, it is parsed and returned with `HiddenRecord`.
- **BinXml** (`BinXml/`): `BinXmlParser` builds nodes, `Renderer` substitutes template values into an `OutElement` tree, and the outputs are written from that tree.
  - Elements inside template definitions carry a 2 byte dependency id after the token. Record-level elements and nested BinXml (type 0x21) values do not. Forwarded events have no templates, so getting this wrong is what broke them (issue #15).
  - Names and template definitions are either inline (their offset is the current position) or references to an earlier offset in the chunk. Template definitions are cached per chunk by offset.
  - ValueText tokens are a type byte followed by the value (strings are length-prefixed).
  - MS-EVEN6 says an element whose dependency value is NULL is not rendered, but they are (as old EvtxECmd and the Rust parser do). Leaving them out dropped `<Binary></Binary>` and empty `<Data>` from many records.
  - CharRef, EntityRef, CDATA and PI tokens are supported.
- **Values** (`ValueFormatter`) keep the old EvtxECmd text formats: hex for HexInt, `0x..` for size_t, and SIDs read by their subauthority count. A FILETIME or SYSTEMTIME that is not valid is shown as hex. Runs of control characters become ", ". Real64 arrays are supported. String arrays keep their empty items (PR #286; joined with ", ", so `a, , b`), as Rust splits them: a map that picks items by position must allow for them, and the 6013 map skips the leading ones. A Boolean is True when any of its 4 bytes is nonzero, as in Windows and the Rust parser (GroupPolicy 5126 stores `00-00-01-00`; issue #281).

## Output

The old code built XML text and reloaded it into XmlDocument, XPathDocument and Json.NET. The new code writes all of these from the tree, and reproduces the old output byte for byte (except for fixes such as no double escaping of `&amp;`). Keep it that way: the corpus comparisons depend on it.
- `XmlTextOutput` matches XmlDocument's beautified output (`ConvertPayloadToXml`, `--xml`).
- `Payload` is the EventData/UserData XML with LF line breaks, as the old XmlReader extract had them.
- `JsonOutput` matches Json.NET's `SerializeXmlNode`: `@attr`, `#text`, arrays for repeated names, `null` for `<x/>` and `""` for `<x></x>`. The payload uses LF (`PayloadAsJson`); the whole event uses CRLF (`EventAsJson`, for `--fj`).
- `OutNavigator` is an XPathNavigator over the tree. Maps run their XPath queries against it, with the same values an XPathDocument of the event XML had: no xmlns attributes, whitespace-only text dropped, CRLF in text.
- `RenderingInfo` (from forwarded events) is JSON, and EvtxECmd writes it as the last CSV column.
- CSV (CsvHelper 34): `EventRecordCsvWriter` (a `CsvRecordWriter<EventRecord>`, since the library has no CsvHelper attributes) lists the columns in their order, `TimeCreated` in `--dt`, `Recovered` only with `--rr`. `CsvOutput.Options` keeps CsvHelper 33's bytes: True/False, quotes only for a comma, quote, CR/LF or a leading/trailing space (not a tab, which `CsvQuoting.WhenNeededOrWhitespace` would quote), UTF-8 with a BOM.
- `EventLog.PreparePayloadJson`/`PrepareXml` build the JSON or XML while chunks are parsed in parallel.

## Maps

- `EventLog.LoadMaps` deserializes every `*.map` in parallel (YamlDotNet is most of a small log's run time), then, in name order, validates it (FluentValidation), and keys it by `EventId-Channel-Provider`. It returns true when a map had errors. A second map for the same key is skipped with a warning (issue #241 was a check that left out the provider, so it threw).
- A map's `Lookups` translate values; `Maps` combine XPath `Values` into a property with `PropertyValue` (`%name%` placeholders).
- `EventRecord.MapValue`: a `Value` that is a path gives the first node's text; an expression (issue #99, e.g. `round(a div b * 100)`) gives its result, numbers formatted like XPath's `string()`, NaN/Infinity as not found. XPaths are compiled once and checked when maps load. Older EvtxECmd versions drop the event when a Value is an expression, and `--sync` gives them the repo's maps, so maps in the repo don't use expressions yet.

## Error model

- `EventLogParseException` (`Offset`, `Field`) means the file is not an event log ("Invalid signature! Expected 'ElfFile'").
- Everything else is logged (Serilog) and listed in `EventLog.ErrorRecords`/`ChunkInfo.ErrorRecords`, and parsing continues.
- `--co` (Issues #259, on by default, `--co false` turns it off): the console messages also go to `<ts>_EvtxECmd_<version>_ConsoleLog.txt` (`ConsoleLog.cs`; `ts` is the UTC time of the output file names) in the first of `--csv`, `--json`, `--xml`, with the `[HH:mm:ss.fff LVL]` template; without an output directory there is no log file (no warning: `--co` is on by default). The same `ConsoleLog.cs` is in every EZ Tools CLI tool. `DateTimeOffsetFormatter` uses `--dt` only when the placeholder has no format of its own (the log template's `{Timestamp:HH:mm:ss.fff}` was shown with `--dt`).
- EvtxECmd exit codes are only 0 and 1. 1 is a failure of the tool: a bad argument, a missing -f/-d path, a file that can't be opened or read (in use and not readable raw, IO error), a folder under -d that can't be read (reported as "Unable to read folder <path>: <reason>" and the run goes on; net10.0 uses the `EvtxFinder` FileSystemEnumerator, net472 the AlphaFS `ErrorFilter`, without `ContinueOnException`, which would skip such folders without calling it), or output that can't be written. Damaged files (not an event log, record errors) are reported and exit 0.

## Tests

`evtx.Test` (net10.0) references the library and EvtxECmd. `TestFiles/` and the maps are copied to the output.
- `BinXmlTests` (with `EvtxBuilder`/`ChunkBuilder`, which build chunks token by token): templates, nested BinXml, forwarded-style records, references, hidden records, bad input. Add regression tests here.
- `SampleTests`: the gzipped samples from omerbenamram/evtx (MIT) in `TestFiles/rust-evtx` (see the README there). The record counts match the Rust `evtx_dump` 0.12.3; `RecoveredRecords` pins what `--rr` finds in each (`Microsoft-Windows-WorkFolders%4WHC.evtx`: a cleared chunk with two records, forensicmatt's parse-empty-pages test). `BinXmlTests` builds slack, cleared chunks, wrong templates, bad names and copies with `ChunkBuilder.EndOfLiveRecords`/`Cleared`/`TemplateInstanceWithId`.
- `CliTests`: EvtxECmd output and exit codes. `MapTests`: every map in `evtx/Maps` loads, with no duplicates.
- `CorpusTests`: every `.evtx` in a local collection that is not in the repo, `Corpus/EventLogs` next to the repo (or `EVTX_CORPUS`). Never copy its files into the repo.
- Validation against the old EvtxECmd and the Rust parser over the corpus plus the DFIR Artifact Museum (1,039 logs): the counts match Rust (1,614,510 records vs 1,614,500; the 10 extra are in a ForwardedEvents chunk that Rust drops), and payload JSON and map fields match the old Json.NET/XPathDocument results for every record.

## Versioning and release

- The library's version comes from the git tag through MinVer (bare tags like `2026.10.0`). There is no `<Version>` in its csproj. The 2026.5.0 tag is not in master's history, so MinVer ignores it.
- EvtxECmd has `<Version>` in its csproj, bumped by hand. It is not packed.
- To release the library: push to `master`, then `git tag <ver> && git push origin <ver> && gh release create <ver> --verify-tag --generate-notes`.
- `.github/workflows/publish.yml` is identical to GuidMapping's. It packs, validates and tests on PRs and on pushes to `master`. When a GitHub Release is published, it pushes to NuGet.org with trusted publishing (`NuGet/login` with the `NUGET_USER` repo variable, `EricRZimmerman`).
- Dependabot (`.github/dependabot.yml`) opens monthly PRs for GitHub Actions and NuGet updates.
- Release builds are staged, signed and zipped by `Build-ZimmermanTools.ps1` in the get-zimmermantools repository (cloned next to this one). Its program table says what goes in this tool's download zip (the files taken from the build, folders copied from the repositories, files kept from the current release zip); a new output file, a content folder or a change in how the tool is built (single file, another framework) needs that entry updated.
- pdbs are embedded in the assemblies (`DebugType embedded`, `EmbedUntrackedSources`) and Release builds set `ContinuousIntegrationBuild` (source paths `/_/...`), both in `Directory.Build.props`: stack traces and Exceptionless reports have file and line numbers, and no .pdb file ships. Don't add `DebugType` (or `DebugSymbols`, `IncludeSymbols`, snupkg) to project files.
