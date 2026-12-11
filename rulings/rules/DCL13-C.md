# DCL13-C

- **Rule text:** [DCL13-C at 98706f871dd6](https://github.com/cmu-sei/secure-coding-standards/blob/98706f871dd6/content/4.sei-cert-c-coding-standard/08.recommendations/06.declarations-and-initialization-dcl/15.dcl13-c.md) (see
  `rule-text-map.json`).
- **Ruled:** 2026-09-30; 2026-10-07; amended 2026-12-04; 2026-12-11.
- **Evidence:** private record `DCL13-C`, papers `5c1753a`.
- **Our contributions:** this page's text at the pin includes changes
  from the maintainer's merged pull request 163 to
  `cmu-sei/secure-coding-standards`. We are contributors to CERT's text,
  not its authors.
- **Differs by preset:** no (P/coincide).

## Rulings

- **DCL13-C/2026-09-30/form, the checkable form.** A pointer parameter of a
  function definition, declared pointer-to-non-const, through which the
  body never writes: directly, through an alias, or by passing it to a
  callee whose parameter is not pointer-to-const. An unknown callee
  counts as a write. Storing the parameter into a structure member of
  non-const pointer type counts as a write. Amended 2026-12-04, because the
  labels already read it this way and the text did not say so: the
  parameter, or a pointer into its pointee, that outlives the call as a
  pointer to non-const also counts as a write. That covers returning it,
  and storing it into any object of non-const pointer type that outlives
  the call, such as a static or file-scope array. Deterministic.
- **DCL13-C/2026-09-30/shallow, const is shallow.** As in C, a write through
  a pointer member of the pointee is not a write through the parameter,
  while a write to an array or nested-structure member of the pointee is. A
  project suppresses the finding where it wants deeper intent.
- **DCL13-C/2026-09-30/interface-fixed, fixed signatures.** A signature
  fixed by a function-pointer slot that the function is visibly assigned to
  is a finding in every preset. The oracle tags it `interface-fixed
  signature`, and default-preset scoring counts it as a false positive.
  Every other signature, public API included, is a finding.
- **DCL13-C/2026-12-11/access-path, const qualifies the access path.**
  `const` on a pointer parameter says what the function does through that
  pointer, not that the memory is protected. So a pointer reached from the
  parameter that leaves the declared pointee does not block the finding,
  even where the body writes through it or passes it to a callee whose
  parameter is not pointer-to-const. Two cases:
  - The parameter variable is reassigned to point at another object, for
    example one reached through a pointer member, and is then written
    through or passed on.
  - A cast that discards const steps past the declared pointee into other
    memory in the same allocation, for example a wrapper's underlying object
    stored right after the wrapper's own structure.
  A cast that silently drops const is what the rule asks a developer to
  notice, so it does not excuse the parameter. CERT's own text says so on
  both counts. A changed pointer is "discarded once the function exits",
  so only the pointed-to value is the concern. Casting away const to work
  around a missing qualifier "violates EXP05-C", which reports the cast
  itself (P/overlap). Writing to the declared
  pointee itself, directly or through an alias into it, still counts as a
  write under the form ruling.
- **DCL13-C/2026-12-11/any-layout, a path that can reach the pointee.**
  A pointer the function obtains from its parameter, through a member, a
  chain of members, a lookup, or a walk over a collection, may on some
  program state point back into the declared pointee itself, for example
  a member that starts out pointing at an array embedded in the same
  object, a parent or context pointer that is the object itself for a
  top-level instance, or a list of objects that includes the parameter's
  own. A write through such a pointer, or passing it to a parameter that
  is not pointer-to-const, is a write to the pointee on that state, so
  the finding is a false positive. The label's confidence is medium
  unless the path always reaches the pointee. A path that can only ever
  reach other objects is judged under the access-path and shallow
  rulings instead.
- **DCL13-C/2026-12-11/callee-contract, a callee is judged by its
  prototype.** A pointer-to-const parameter in a callee's prototype is that
  callee's statement that it does not write the pointee. When the function
  passes its parameter only to such parameters, the finding stands even
  where the callee itself keeps the pointer past the call, hands it back,
  or stores it, as pointer to non-const, or later frees it. The callee's
  cast that discards const is reported where it is written (EXP05-C,
  P/overlap), and the outliving-the-call clause of the form ruling covers
  what the function itself does, not what a callee does behind a
  pointer-to-const parameter. The function's row becomes a write only if a
  pointer to non-const that a callee hands back into the pointee is then
  written through, or passed to a parameter that is not pointer-to-const
  whose reachable definitions write it, by the function or anything it
  calls. Three reasons:
  - Adding const to the parameter compiles without a new cast, so the
    signature the rule asks for is reachable as written.
  - The C library has the same shape. strchr takes pointer to const and
    returns pointer to non-const, and C23 made such functions preserve the
    qualifier, which places the fault in the callee's interface rather than
    in its callers.
  - Releasing an object is not a write of its contents in common practice:
    C++ permits delete through a pointer to const.
- **DCL13-C/2026-10-07/presets.** Default, strict and pedantic report the
  same form.

## Related rulings

- DCL00-C owns objects other than parameters; DCL13-C owns
  const-qualifying pointer parameters.
- Severity Low, per CERT (E11).
