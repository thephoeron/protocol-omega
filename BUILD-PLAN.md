# protocol-omega build plan

This is the implementation plan from [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

Each milestone starts only after Colin approves it, with a draft pull request
and a short plan. One pull request is open at a time, and history is never
rewritten. The survey is done; see [SURVEY.md](SURVEY.md). This plan covers
v0.1; the pitch's roadmap lists what comes later.

## Decided

- **A new implementation from scratch**, not a contribution to an existing
  generator or a layer on one.
- **Trustless:** text from a specification is never read or run as Lisp. The
  pitch's "The trust boundary" is a requirement, not an option.
- **Pinned hosts** are an option that users can turn on. Only the details in
  D6 are open.

## Open decisions

These are Colin's to make. Each has a recommendation, and nothing below is
changed in the repository until it is answered.

- **D1, macros or plain definitions** (before M1). The README sketches
  `defservice` and `defrequest`. Recommended: plain `defclass`, `defgeneric`
  and `defmethod`, in generated files and by hand, and removing the export
  `defrequest`, which would have no use. The pitch shows both side by side.
- **D2, dependencies** (before M1). Recommended: keep closer-mop and
  alexandria; move dexador to a system of its own; replace yason with jzon;
  drop serapeum, json-mop, uri-template and simple-config. The pitch gives the
  reason for each. It costs CMUCL, where jzon doesn't load today.
- **D3, what an operation returns** (before M3). The README leaves open
  whether a response wraps everything or is only the body. Recommended: both,
  as two values: the body, then the response object.
- **D4, null, false and absent** (before M2). Recommended: `:null`, `nil` and
  an unbound slot.
- **D5, operation names** (before M3). `Books_Get` can become `books-get`, in
  the specification's order, or `get-books`, verb first. Recommended:
  `books-get`. It needs no guess about which word is the verb, and an API's
  operations sort by what they act on. Verb first reads more like English.
- **D6, the details of pinned hosts** (before M5). Recommended: in v0.1, off
  by default. When it is off, credentials go only to the scheme, host and port
  of the session's base address, and a redirect or link that leads elsewhere
  signals an error with a restart to go on without credentials. When it is on,
  a request to any host not on the list is refused before connecting, the base
  address included. HTTPS only, unless the user allows HTTP for a named host.
- **D7, long-running operations** (before M5). In Azure's files, 28% of
  operations are marked so. Recommended: v0.2. In v0.1 such an operation
  returns its first answer with the headers, so a user can poll by hand.
  Putting it in v0.1 makes clients for Azure complete sooner and adds about a
  milestone.
- **D8, layout** (before M1). Recommended: move `package.lisp` and
  `protocol-omega.lisp` into `src/`; keep the package `protocol-omega`, its
  nickname `omega` and the exports `service`, `session`, `request-object` and
  `response-object`; add packages under `protocol-omega/` for the layers, and
  the systems `protocol-omega/generator`, `protocol-omega/dexador` and
  `protocol-omega/test`.
- **D9, authorship lines** (before M1). Colin wrote what is here, and Claude
  would write most of what comes. Recommended: both names in `:author`, Colin
  as `:maintainer`, and one copyright line in LICENSE and the file headers
  with the years 2022 to 2026 and both names.

## Standards for every milestone

- Common Lisp by the [LLTHW style guide][llthw]; scripts in Common Lisp too.
  No reader conditional where a portable way exists.
- SemVer 2, strictly. The version change is the pull request's last commit.
  A changelog entry for each change that a user can see.
- Public names stay compatible. A break, or changed output for the same
  specification, is Colin's decision.
- Tests in cl-falsify. Every exported symbol tested, branch coverage measured
  on SBCL with sb-cover and attached to the pull request, and each test shown
  able to fail. Each states a prediction that could be false. Trial counts are
  chosen to bound the failure rate, and seeds are recorded. A pass is reported
  as corroborated, never as proven. cl-falsify's tools that aren't used are
  named, with the reason.
- Known answers wherever a reference exists: the examples in the OpenAPI
  documents, and RFC 6901 for JSON Pointer.
- Tests read CR LF and LF the same way.
- CI on Linux, one job for each Lisp, each showing its own result: SBCL, CCL,
  ECL, ABCL, Clasp, CLISP and CMUCL, from their latest binary releases (Clasp's
  nightly package, on Ubuntu 24.04). SBCL's checksum is verified, and only SBCL
  must pass. It runs when Lisp source, a system definition or the workflow
  changes, on push and pull request, and by hand.
- After a run, one GitHub issue for each implementation that fails, with the
  log lines and the cause. A bug here is fixed on the pull request that showed
  it. If a dependency is the cause, that Lisp's job is dropped, and the README
  and the pull request say so.
- Each milestone lists what may behave differently on LispWorks 8.1 for
  Windows.

## M1. Bring the repository up to standard

What is here, against those standards. Nothing in this table has been changed.

| Now | Change | Why |
| --- | --- | --- |
| `.asd`: eight dependencies | As D2 decides | Three don't load on every Lisp in CI, one gives text to the Lisp reader, four have no use |
| `.asd`: no tests, no `:in-order-to` | Add `protocol-omega/test` on cl-falsify | There are none |
| `.asd`: `:author` only | As D9 decides; `:mailto` stays | Credit for each author's own work |
| `.asd`: defines a package for itself; names systems by symbol | Plain `defsystem` with strings, as in hyperlattices | Fewer packages, one style |
| `package.lisp` exports five names, none defined | Each is defined, or removed as D1 and D8 decide | Every exported symbol must be tested |
| Sources at top level | As D8 decides | As in hyperlattices |
| File headers with `;;` | `;;;;` | Style guide |
| No CI | Add the workflow | Standard |
| `docs/` with the hacker theme, and `README.md` as its page | The minimal theme through `remote_theme`, with `index.md` | hyperlattices, cl-structural-diff, open-blackfire and cl-dmrg all use it |
| No changelog | Add one, starting at 0.0.1 | Standard |
| README without tested Lisps or credits | Add both. The 2022 notes stay | Standard |
| LICENSE: MIT, 2022, one name | As D9 decides | Copyright of the new work |
| VERSION 0.0.1 | 0.0.2 for this milestone, 0.1.0 at the release | SemVer 2 |
| `FUNDING.yml`, `.gitignore`, history | No change | In order |

### F1.1 System and packages

- Apply D1, D2, D8 and D9 to the system definition, the packages, the headers
  and LICENSE.
- Define the condition hierarchy, with a located error that carries the file
  and the JSON Pointer.

### F1.2 Tests and continuous integration

- Set up `protocol-omega/test`, a runner that exits non-zero on failure, and
  the sb-cover script.
- Add the workflow. cl-falsify is checked out from GitHub until Quicklisp's
  dist has it.
- List each implementation, version and result in the README.

### F1.3 Documentation site

- Change the theme and add the landing page, with links to the three plan
  documents.

## M2. From text to typed objects

### F2.1 Safe JSON

- Build plain data from jzon's event reader, with limits on file size, depth,
  string length and number of values, and an error for a duplicate key.
- Set the default limits well above the largest seen in Azure's files: 4.6
  million characters, depth 20, 57,902 characters in a string, 200,839 parser
  events.
- Test each limit at its value and one past it, and very deep input on every
  Lisp.
- Test that no package gains a symbol, whatever the input.

### F2.2 The specification parser

- A table for each version: kinds of object, their fields, and the parser of
  each field.
- The dispatcher that walks plain data by that table and makes typed objects
  that know where they came from.
- The policy for undefined fields and for `x-` fields, and the report.
- Test that every wrong type, missing required field and undefined field gives
  an error with the right pointer, by changing one place in a valid document
  at a time.

### F2.3 Swagger 2.0

- The table for 2.0, with the Azure extensions v0.1 uses: `x-ms-pageable`,
  `x-ms-enum`, `x-ms-discriminator-value`, `x-ms-client-name`, `x-nullable`,
  `x-ms-parameter-location`, `x-ms-error-response` and
  `x-ms-skip-url-encoding`.
- Known answers from the examples in the 2.0 document.

### F2.4 References

- JSON Pointer (RFC 6901), with its own examples as tests.
- Files below a root, checked on the true name. Test `..`, absolute paths,
  symbolic links, and Windows forms such as drive letters and backslashes.
- Refusing web addresses, and the function a caller may pass instead.
- Cycles through properties, and an error for a reference that leads only to
  itself.

### F2.5 OpenAPI 3.0

- The table for 3.0: `components`, `requestBody`, `content`, `servers`,
  `nullable`.
- Test that one API written in 2.0 and in 3.0 gives the same model.

## M3. From typed objects to a file

### F3.1 Model and names

- The model shared by all versions, and the choice of operations by tag, name
  or path, with unreached schemas left out.
- The mapping from names to Lisp names, collisions, reserved names, and the
  caller's table of names.
- Test as properties: every name maps to letters, digits and hyphens; no two
  things in one client share a name, nor do two slots along one line of
  superclasses; the result doesn't depend on the order of
  the input.

### F3.2 Schemas

- Classes, superclasses from `allOf`, copying where precedence can't be
  reconciled, discriminators, maps, `oneOf` and `anyOf`.

### F3.3 Forms and files

- One function for each kind of definition, from the model to a form.
- The layout, and printing under fixed printer settings, in UTF-8 with line
  feeds.
- Reading back with `*read-eval*` off, comparing, and only then putting the
  file in place. An existing file that this library didn't write is never
  replaced.
- The generated system definition.
- Test that the output is the same, byte for byte, on every Lisp in CI.

### F3.4 Attacks on the trust boundary

These tests exist to falsify the guarantee in the pitch.

- An independent checker that reads a generated file and accepts only the
  fixed operators, the client's own symbols, the exported runtime symbols that
  the library uses, and literals. It shares no code with the generator.
- Hostile strings put into every string and every key of valid
  specifications, one place at a time, by cl-falsify generators: quotes, bars,
  `#.`, comment marks, line breaks, format directives, package prefixes,
  numbers such as `1e5`, names of `cl` symbols, null characters and
  right-to-left marks.
- Hand-made specifications that repeat the published attacks: CVE-2016-5641
  (path keys, titles and descriptions), GHSA-rjwr-m7qx-3fjr (a line break in a
  description) and CVE-2026-105801.
- For each case, one of two results: a located error, or a file that the
  checker accepts. In both, no variable that a hostile string tries to set has
  changed, and no package but the client's has a new symbol.
- Show that these tests can fail: put faults into a copy of the emitter on
  purpose (a title in a comment, a name interned without the mapping, a string
  joined into source) and record that each one is caught.

## M4. The first client

### F4.1 Generator interface

- One function that writes a client and one that returns its forms, and the
  report of what was left out.

### F4.2 Check on published specifications

- A script in Common Lisp that generates clients from Azure's files at a fixed
  commit, compiles them, and counts errors by kind. It runs by hand, not in
  CI, since the set is large.
- Record how many of the 16,510 files parse, generate and compile, and why the
  others don't.
- A few small files from other publishers and versions as fixtures, each with
  its license checked.

### F4.3 Reading a client

- Test the mechanical criteria under "What idiomatic means here" in the pitch.
- Colin reads a generated client and says what a person would have written
  differently. Naming rules can still change here without breaking anyone.

## M5. The runtime

M4 needs only names and stubs of the runtime. This milestone fills them in.

### F5.1 Objects and JSON

- Classes to JSON and back, by `schema-properties`: null, false and absent,
  unknown properties, discriminators.
- Test the round trip as a property over random values of random schemas.

### F5.2 Requests

- Path, query and header values: percent-encoding, arrays in each
  `collectionFormat`, booleans and numbers.
- The transport function, a transport that answers from memory for tests, and
  the Dexador transport in its own system.

### F5.3 Responses and conditions

- Choice of class by status, `default`, two values, the `service-error`
  hierarchy, and restarts.
- Limits on what is read from a server.

### F5.4 Credentials

- API key, basic and bearer, from a string or a function. Test that no
  credential appears in printed objects, conditions or logs.

### F5.5 Pinned hosts

- The list of allowed hosts on a session, checked before each connection, and
  the behaviour when there is no list, as D6 decides.
- Redirects followed by the library, with the same check for each hop.
- Test with a transport that records every host it is asked for: a hostile
  base address, a redirect, a next link, a header that names a
  long-running operation, a user name in an address, a different port, a
  different scheme, and hosts that differ only in letter case, a final dot or
  non-ASCII letters.
- Test that a specification can't set or widen the list.

### F5.6 Paging

- Functions over pages and over items, following `x-ms-pageable`, with a limit
  on the number of pages and an error when a link repeats.

## M6. Documentation, review and first release

### F6.1 Documentation

- README with a worked example, tested Lisps and credits.
- Pages in `docs/`: quick start, examples, API reference for every exported
  symbol, and a page on the trust boundary: what is guaranteed and what isn't.

### F6.2 Full code review

- Review the whole library for correctness, portability, declarations, safety
  and system definition. Fix what it finds.

### F6.3 Release

- Confirm branch coverage, or list each branch not reached with the reason.
- Set the version to 0.1.0. Colin merges, tags and releases.

[llthw]: https://github.com/thephoeron/LLTHW/blob/469f87c/book/1-01-07-style-guide.md
