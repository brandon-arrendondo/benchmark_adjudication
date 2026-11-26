# MSC13-C

- **Rule text:** [MSC13-C at 98706f871dd6](https://github.com/cmu-sei/secure-coding-standards/blob/98706f871dd6/content/4.sei-cert-c-coding-standard/08.recommendations/15.miscellaneous-msc/11.msc13-c.md) (see
  `rule-text-map.json`).
- **Ruled:** 2026-10-07.
- **Evidence:** private record `MSC13-C`, papers `5c1753a`.
- **Differs by preset:** no (P/coincide).

## Rulings

- **MSC13-C/2026-10-07/disposition, keep.** Juliet-verified (CWE-563), so it
  ships (aurora-lint 2026-09-26). The rule reports a value stored to an
  automatic object and never read on any path before it is overwritten
  or the object's lifetime ends, and a local that is never used.
- **MSC13-C/2026-10-07/exceptions, EX1 honoured.** Amended 2026-11-25
  (Brandon): labels read the 2026-10-07 wording both more broadly and
  more narrowly, because it did not say what a default value is. A
  default initializer that is never read before it is overwritten is
  CERT's written exception and is not reported (`int x = 0; ... x =
  f();`).
  - *A default value* is a constant expression written as the
    declaration's initializer: `0`, `-1`, `NULL`, `false`, a character,
    `sizeof`, an enumerator, and a macro that expands to a constant,
    such as an error or success code, or a sentinel like
    `INVALID_HANDLE_VALUE` or `ERR_CORRUPT`; and a brace list of them
    (`= {0}`). CERT's text gives 0 as its example of a default value;
    it is an example, not a limit, and the reason CERT gives (a default
    guards against reading an uninitialized value, EXP33-C) holds for
    any constant.
  - *Overwritten, or never read on a path.* The exception also covers a
    path that leaves the block or function (a `return`, a `goto` out of
    the block, the end of the block) before any read and before the
    default is overwritten: the default is never read there either, and
    the paths that do read the object read it after an overwrite. It
    does not cover a variable that nothing reads at all, which is
    reported as unused whatever its initializer (`int unused = 0;`).
  - *Not a default value:* a string literal (`const char *s = "none";`)
    or a compound literal, whose address is the value; a computed
    initializer or one that calls a function (`= f()`), even one that
    returns a constant; one that reads an object (`= errno`, `= other`);
    and a constant assigned after the declaration rather than written
    as its initializer. Such a value is reported when it is never read.
- **MSC13-C/2026-10-07/resolution.** Reaching definitions are keyed by
  declaration, not by name (E2).
- **MSC13-C/2026-10-07/presets.** Default, strict and pedantic report the
  same form.

## Related rulings

- Severity Low, per CERT (E11).
