# CMS MODULE: an absolute storage image at the address it was loaded at (X'20000'); a program that calls another MODULE must be loaded with `origin 30000`

Source: CMS spike MVS-2249, parts MVS-2250/MVS-2258 and MVS-2252 (Paperclip). cc370 PR #962 (draft, `spike/vm-cms`,
head `9d38eff`), `internals/vm-cms.md` sections 5 and 7; for the format: cc370 PR #963 (draft, `spike/cms-module`,
head `df7b828`), `internals/cms-module-format.md` section 9. Platform: own throwaway container, image
`rosspatterson/vm370:1.6.12` (CMS CE V1 R1.2), 2026-12-01. Container results, not stand results.

## Finding

- `load hello (clear` puts the program at the start of the user program area, **X'20000'**. The load map (file
  `LOAD MAP A5`, rewritten by every `LOAD`) shows `HELLO    SD 020000`.
- `genmod hello` writes the storage image as `HELLO MODULE A1` (`V` format; 3 records, LRECL 176, for a 169-byte
  program). Typing `hello` then loads and runs it. A MODULE is **not relocatable**: it is generated at the address
  it was loaded at and starts there. Without `origin` that is X'20000'.
- A MODULE that is called as a command from a program is loaded at X'20000' too. The program that calls it must
  therefore be loaded elsewhere: `load svc202 (clear origin 30000`, then `genmod svc202`. The manual says the same
  (CMS User's Guide p. 243: load the caller higher).
- A system MODULE is found like any command: `listfile * module *` shows `ASSEMBLE MODULE S2`, `COPYFILE MODULE S2`,
  `FILEDEF MODULE S2`, `LISTFILE MODULE S2` and many more.

## Evidence

Probe `svc202.assemble` builds an EPLIST and a PLIST and calls `PLSHOW` (a MODULE, so at X'20000') through `SVC 202`,
then calls `ERASE` twice:

```
> load svc202 (clear origin 30000
> genmod svc202
> svc202
R0=0003016C R1=0003011C
...
FENCE X'FF' REACHED
ERASE RETURNED NORMALLY
ERASE TOOK THE ERROR RETURN
Ready(00028);
```

The addresses (`0003016C`, `0003011C`) lie above X'30000'. The first attempt without `origin` did not come back to
`Ready;`: the probe run timed out, the console no longer answered, and the virtual machine had to be logged on again.
What exactly happened to the storage was not analysed; the reading "the caller is overwritten by the called module" is
the manual's and the spike's, not a recorded dump.

## Related (MVS-2252, from the result document)

- GENMOD rejects `RLDSAVE` on this release (`INVALID OPTION RLDSAVE`, RC 24): the MODULE carries **no relocation
  data**. A MODULE loaded at another address is another MODULE.
- Entry point: `--entry`, else the first END-card address, else the first TXT address of the load; for `hello` the END
  address X'20018' wins.
- Details of the record layout: `internals/cms-module-format.md` on PR #963, quoted there as `module:sequence`.

## Not verified

`main` returning a value other than 0 on CMS, programs with arguments, and the registers at entry (R12 and R15 at entry
were not recorded; the manual gives R1 = PLIST, R13 = save area, R14 = return address, R12 = entry point).
