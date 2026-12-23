# Obscure Systems Games DB for MiSTer - Arduboy

**Public testing release.** Game files are hosted in the OSGDB Internet Archive item and installed through MiSTer Downloader.

272 normalized 32 KiB Arduboy binaries. The primary set is all 176 files from the [collection referenced by the official MiSTer core](https://github.com/uXeBoy/ArduboyCollection), including its utility and demonstration software in a separate folder. Additional games are selected from the [community HEX collection](https://github.com/ericlewis/arduboy-fx-collection). Every Intel HEX record checksum and 32 KiB flash address range was validated, and all were converted to BIN with FF padding. The source HEX files omit the EOF record, so the BIN conversion avoids relying on the core's HEX termination behavior. Exact flash duplicates and clear additional builds of already represented titles are held in the sources. Additional games still require gameplay tests; FX external data is not included. Original source archives, license table and catalog dispositions are retained locally.

### Installation

```ini
[ajgowans/osgdb-arduboy]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-arduboy/db/db.json.zip
```
