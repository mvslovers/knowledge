# VM/370 CE: a binary TEXT deck gets through the card reader only after `devinit 00c ... sockdev ebcdic eof`; the default reader is ASCII

Source: CMS spike MVS-2249, parts MVS-2250/MVS-2258 and MVS-2251/MVS-2254 (Paperclip). cc370 PR #962 (draft,
`spike/vm-cms`, head `9d38eff`), `internals/vm-cms.md` section 8, "a binary TEXT deck through an EBCDIC reader".
Platform: own throwaway container from `rosspatterson/vm370:1.6.12` (Spinhawk, CMS CE V1 R1.2), 2026-12-01. Container
result, not a stand result. Repeated from the recipe by a second person (QA) with the same output, and with a
30-card deck that does file I/O.

## Finding

- The image configures the reader (device 000C) as a socket device `SOCKDEV ASCII` (`000C 3505 localhost:3505 SOCKDEV
  ASCII TRUNC EOF` in the image's `hercules.conf`): every byte is translated ASCII to EBCDIC, lines are truncated at
  80 columns, the end of the connection is end of file. That carries source text, **not binary cards**: a TEXT deck
  (X'02' in column 1, binary address and data fields) is corrupted by the translation.
- Binary decks go through if the same device is bound again with `EBCDIC`, at the **Hercules console** while the guest
  runs (`devinit` is a Hercules command, not a CP command; not a second reader, `hercules.conf` is not changed):

  ```
  devinit 00c localhost:3505 sockdev ebcdic eof
  ```

  Messages: `HHCSD007I Device 000C unbound from socket localhost:3505`, `HHCSD004I Device 000C bound to socket
  localhost:3505`, `HHCPN098I Device 0:000C initialized`.
- The reader has to be started in the guest first, as `OPERATOR` (`start c`; for a punch `start d class a`).
- The deck is sent in **one connection**, with a `USERID MAINTC` card in front, written in EBCDIC and padded with blanks
  to 80 bytes (nothing is translated any more), and **no `:READ` card**. CP consumes the `USERID` card; the spool file
  then has exactly the deck's cards (8 records for the 8-card deck).
- The reader's socket is bound to the loopback interface inside the container, so the sending side must run in the
  container: `docker exec -i <container> netcat -q 0 localhost 3505 < deck.bin` (a connection to the mapped host port
  does not reach the device).
- In the guest: `readcard hello text a` stores the file (`HELLO TEXT A1`, `F 80`, 8 records), then `global txtlib
  gcclib`, `load hello (clear`, `genmod hello`, `hello`.

## Evidence

Deck: `hello.o`, 640 bytes = 8 cards, from a C `hello` through `cc370 -mcms` and `as370`. Console (excerpt):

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

`LOAD` resolved `@@CRT0`, `@DSTAKIN`, `@DSTAKOT` and `PUTS` from `GCCLIB TXTLIB` (251 entries, all upper case, at most 8
characters). Without the `GLOBAL`, another deck of this kind gave the three undefined names `@DSTAKIN @DSTAKOT @@CRT0`
and `Ready(00004);`.

## Limits

- The cards read back were not compared card by card. The evidence is that `LOAD` took ESD, TXT, RLD and END cards and
  that the MODULE made from them printed its text.
- The text reader path (default `ASCII`) works for source: `{ printf 'USERID  MAINTC\n'; printf ':READ  HELLO    ASSEMBLE\n';
  cat hello.assemble; } | netcat ...`, then `readcard * *` takes the name from the `:READ` card (18 records for a
  17-line file).
- CMS to host: the emulated punch must write raw bytes (the punch device bound with `ebcdic`); a punch that converts
  to ASCII destroys binary cards (the raw mode was set with `devinit 00d <file> ebcdic` and a flush, per the MVS-2252
  result). The raw punch file of `punch hello text a (noheader` was 13 cards: four banner cards,
  a `USERID` card, the 7 deck cards and a blank card.
- In the run the reader had been started (`start c`) before the `devinit`; the opposite order was not recorded.
