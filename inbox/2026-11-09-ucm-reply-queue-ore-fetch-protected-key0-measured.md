# The outstanding replies (UCM reply queue): OREs cannot be read in key 8, a copy in key 0 works

Date: 2026-11-09. System: a long-lived MVS 3.8j test system, RAKF 2.0.0. Found while showing the outstanding WTORs on the SYSLOG panel of the `sdsf` project. Control block layouts taken from `IEECUCM`, `IHAORE` and `IHAWQE` (MVS/CE 2.1.4 AMODGEN, in `mvs38src/work/macros/`), libc370 headers `ibm/mvs/cvt.h` and `ibm/mvs/ieecucm.h`.

## The chain

`PSA+X'10'` → CVT, `CVTCUCB` (CVT+X'64') → UCM base. `UCMRPYQ` (UCM+X'1C') is the first ORE, `UCMRQNR` (UCM+X'38', halfword) the count of OREs. Each ORE: `ORELKP` +0 next ORE, `OREID` +4 the reply id (2 EBCDIC digits), `OREXC` +7 buffer flags (`X'20'` OREBUFC: to be deleted), `OREWQE` +12 its WQE. 32 bytes in OS/VS2.

## Measured

- **The UCM is readable in key 8.** A problem-state program in key 8 read `UCMRPYQ` and `UCMRQNR` (UCM at `03E530`, first ORE at `9F2020`).
- **The ORE is not.** The first fetch of the ORE ended in S0C4, `INTC 0004` (protection), PSW `078D2000 00095BD2`, R2 = `009F2020`, the ORE. Job ZSPR JOB02642.
- **In key 0 it is.** After `__autask()` (libc370, SVC 244) and `__super(PSWKEY0)` the same program copied the ORE and its WQE and returned CC 0. Jobs ZSPR JOB02644 and JOB02649.
- **The WQE matches `IHAWQE` byte for byte** (dump of the copy): `WQETS` +13 (8, " 5.54.51"), `WQEJOBNM` +22 (8, "JOB 2636", put in by the subsystem), `WQETXT` +31 (128, "@01 ISFWTOR ..."), `WQEMCSF1` +172 (`X'80'`: routing and descriptor codes present), `WQEROUT` +176, `WQERPYID` +182 ("01"), `WQEDESCD` +184.
- **libc370 `wtorf()` asks with every routing code.** Its WQE had `WQEROUT = X'FFFF'` and descriptor `X'0200'`. A filter by routing code cannot be tested with it.
- **A user without READ on SVC 244 does not get there.** As MVSCE02 (no SVC 244) the authorization or the switch to key 0 failed; the SDSF panel said `REPLIES NOT READABLE` (which of the two steps refused was not told apart).

## How the copy is done safely

- Everything that is written in key 0 is storage that was got in key 8 before the switch (static storage of the module). Nothing is allocated in key 0: storage got in key 0 is key-0 storage, and the program in key 8 can neither store into it nor free it (`MVS-SUP-0002`).
- There is no lock on the chain. The walk stops at `UCMRQNR` + 4, at a fixed maximum, and at any pointer that is zero, not on a fullword, or not below 16 MB.

## Side finding: mvsMF console

`mbt target console TARGET -- "D R,L"` through mvsMF got HTTP 500, "LMOPEN error / Authorization failed - You may not use this service", before the FACILITY profile `MVSMF.CONSOLE` existed on the test system after the RAKF 2.0.0 upgrade. Once it was defined (READ for group ADMIN), `R nn,...` through the same path worked.

## Source

Project `sdsf`: `wtor_read()` in `src/isfst.c`, commits `1e8b339` and `6012f5e`; the probe was a local program and was not committed.
