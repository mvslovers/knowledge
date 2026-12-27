---
id: MVS-CMS-0007
title: A binary TEXT deck gets through the VM/370 CE card reader only after "devinit 00c ... sockdev ebcdic eof" at the Hercules console — the image's reader is ASCII
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md section 8, 'a binary TEXT deck through an EBCDIC reader', and section 10, 'Binary decks' (cc370 PR #962, commit 9d38eff): run 2026-12-01 on image rosspatterson/vm370:1.6.12 (CMS V1 R1.2, Spinhawk), own throwaway container; repeated from the recipe by a second person with the same output and with a 30-card deck that does file I/O"
  - "Read against vm-cms.md on 2026-12-07; the runs were not repeated for this ingest. The console log of the run is kept with the spike's records, not in the repository"
verified_on: 2026-12-01
applies_to: [cc370, mbt]
tags: [vm370, cms, card-reader, devinit, sockdev, ebcdic, ascii, readcard, text-deck, userid, punch, hercules]
related: [MVS-CMS-0005, MVS-CMS-0006, MVS-CMS-0009]
---

## The claim

The image configures the reader (device 000C) as a socket device:
`000C <address> SOCKDEV ASCII TRUNC EOF` in its `hercules.conf` (a loopback address inside the container). Every byte is
translated ASCII to EBCDIC, lines are cut at 80 columns, the end of the connection is end
of file. That carries source text, **not binary cards**: a TEXT deck (X'02' in column 1,
binary address and data fields) is corrupted by the translation. `[tested]`

Binary decks go through if the same device is bound again with `EBCDIC`, **at the
Hercules console** while the guest runs. `devinit` is a Hercules command, not a CP
command. It is not a second reader, and `hercules.conf` is not changed. `[tested]`

```
devinit 00c <address> sockdev ebcdic eof
HHCSD007I Device 000C unbound from socket <address>
HHCSD004I Device 000C bound to socket <address>
HHCPN098I Device 0:000C initialized
```

## The recipe that worked

1. The reader is started in the guest first, as `OPERATOR`: `start c` (for a punch,
   `start d class a`). `[tested]` Otherwise it stays `DRAINED` (`vm-cms.md` section 10).
2. The deck goes in **one connection**, with a `USERID MAINTC` card in front, written in
   EBCDIC and padded with blanks to 80 bytes (nothing is translated any more), and
   **no `:READ` card**. CP consumes the `USERID` card; the spool file then has exactly the
   deck's cards (8 records for the 8-card deck). `[tested]`
3. The reader device is bound to the container's loopback interface only, so the sending
   side must run inside the container: `netcat -q 0 <host> <port> < deck.bin`, with the host and port the device is bound to, for
   example started with `docker exec -i <container> ...`. `[tested]` (the `docker exec`
   wrapper is the usual way in, not a recorded step)
4. In the guest: `readcard hello text a` stores the file (`HELLO TEXT A1`, `F 80`, 8
   records), then `global txtlib gcclib`, `load hello (clear`, `genmod hello`, `hello`.
   `[tested]`

```
> q rdr all
MAINTC   1210 A RDR 000008  01 NONE 12/01 15:15:40
> readcard hello text a
> listfile hello text a (date
HELLO    TEXT     A1  F    80      8      1  12/01/26   15:15
> global txtlib gcclib
> load hello (clear
> genmod hello
> hello
Hello, world
Ready; T=0.01/0.01 15:15:45
```

The deck is `hello.o`, 640 bytes = 8 cards, from a C `hello` through `cc370 -mcms` and
`as370`. `LOAD` resolved `@@CRT0`, `@DSTAKIN`, `@DSTAKOT` and `PUTS` from `GCCLIB TXTLIB`
(`MVS-CMS-0005`). The repeat by a
second person ran another deck of this kind without the `GLOBAL`: `LOAD` then listed
`@DSTAKIN`, `@DSTAKOT` and `@@CRT0` as undefined and ended with `Ready(00004);`. The
same person's 30-card deck opens a CMS file, writes three lines and reads them back, and
`LOAD` accepted it too. So CMS `LOAD` takes a deck that `as370` made, for these two decks.
`[tested]`

## The text path (default ASCII reader)

Source text uses the default reader, with the `:READ` card carrying the name:

```
{ printf 'USERID  MAINTC\n'; printf ':READ  HELLO    ASSEMBLE\n'; cat hello.assemble; } | netcat ...
```

then `readcard * *` takes the file name from the `:READ` card (18 records for the 17-line
file). Read with a fixed name (`readcard hello assemble a`), the `:READ` card becomes the
first line of the file. `[tested; manual: User's Guide p. 117]`

## CMS to host

The emulated punch must write raw bytes: bound with `ebcdic` at the Hercules console
(`devinit 00d <file> ebcdic`). The operator starts the punch for one spool class
(`cp start d class p`), the guest spools its punch to the same class (`cp spool pun
class p`), and a further `devinit` to another file ends the capture. With the file in
class A and the punch started for class P nothing was written. A punch bound with `ascii` destroys binary cards (an 893-byte text file instead
of cards). The raw punch file of `punch hello text a (noheader` was 13 cards (1040
bytes): four banner cards, a `USERID` card, the 7 deck cards and a blank card. `[tested]`

## Not verified

- The cards read back were not compared card by card. The evidence is that `LOAD` took
  ESD, TXT, RLD and END cards and that the MODULE made from them printed its text.
- The start of the reader before the `devinit` was the order of the run; the opposite
  order was not recorded.
- Whether a longer deck needs the closing `devinit` to be complete on the host was not
  measured; the first two captures already had all 1040 bytes before it.
- The `HHCSD018I` / `HHCRD012I` lines (client connected / disconnected) stand after the
  `Ready;` of the previous command in the first run, without a marker for the send.

The helper that would automate this needs the Hercules console (HTTP) for the `devinit`,
not only the reader port. For `devinit` and the `sockdev`, `ascii`, `ebcdic`, `trunc`
and `eof` options of the card reader, the Hercules documentation applies; the spike
does not quote it.
