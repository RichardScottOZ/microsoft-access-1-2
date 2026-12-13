# microsoft-access-1-2

Examples of early Microsoft Access databases for parser testing are available
from university pages and mirrored FTP/CD-ROM archives.

## Princeton University Outdoor Action Program

The [download page](http://www.princeton.edu/~oa/programs/oadown.shtml) lists:

- **Access 1.1:** `WILDORNT.ZIP` contains `WILDORNT.MDB`, a database for the
  Wilderness Orientation Program (about 240 KB zipped).
- **Access 2.0:** `OUTDRPRG.ZIP` contains `OAPROG.MDB`, `OATABLES.MDB`, and
  `OASAMPLE.MDB`, including sample rows.

The [schema documentation](https://www.princeton.edu/~oa/programs/outdrprg.html)
lists table names, field names, types, and lengths for validating parser output.
These are freely published university files, not necessarily public domain;
check their terms before redistributing them.

## CICA Windows CD-ROM mirrors

Access 1.0 shipped in November 1992, Access 1.1 in May 1993, and Access 2.0 in
1994. The `WIN3/ACCESS/` directories on 1993–early 1994 CICA archives are
sources of early Access freeware, public-domain, and shareware databases:

- [April 1994 mirror](https://www.infania.net/misc1/shareware/CICA%20Shareware%20CDROM%20for%20Windows%20(April%201994)/WIN3/ACCESS/)
  includes `00_INDEX.TXT` describing the archives and 1993-timestamped files
  such as `ACCESSV.ZIP`.
- [August 1993 file list](http://cd.textfiles.com/cica/cica9308/FILELIST.TXT)
  predates Access 2.0 and indexes `\WIN3\ACCESS\` packages including
  `ACCPAN.ZIP`, `ACCUT.ZIP`, `CHGPRN.ZIP`, `CONTIN.ZIP`, and `DBTIPS.ZIP`,
  along with `DESCRIPT.ION`.

Check the terms of each package before redistributing it.

## Microsoft Bob benchmark

`UTOPIA.MDB` from Microsoft Bob is a larger real-world Jet 1.1 database
[archived on archive.org](https://archive.org/details/microsoft-bob-v1_00a).
The [msbob repository](https://github.com/gromnitsky/msbob) documents its
SHA-1 (`b933f29f4698a429053d5a6c5bd09260b9727e8b`) and provides scripts to
extract its tables into plain-text fortune files for comparison with parser
output. This archival benchmark is not public domain.
