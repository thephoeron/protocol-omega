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
- **D1, definers.** Requests and services are defined with `defrequest` and
  `defservice`, by hand and in generated files, and the export `defrequest`
  stays. Requests are first-class objects that can be called, and all their
  machinery is in one file, so that no client repeats calls to other libraries.
- **Generated code uses the library's own interface**, and the output is a
  whole source library. **A batch tool** makes many at once.
- **D2 in part, dependencies.** shasht replaces yason, and losing CMUCL is
  accepted. Dexador is required. UTF-8, base64 and JSON are left to existing
  libraries: babel, cl-base64 and shasht. Writing an HTTP client of our own is
  out of scope. simple-config stays, for settings and credentials in files. A URI
  template must be usable as a function that checks and renders its arguments.
- **D6, pinned hosts**, as Colin suggested: every request of a session goes to
  the session's own host. Only the user can add others.
- **The final HTTP request and response can be inspected in full**, and no
  specification can redefine the library, `defrequest` least of all.
- **D7, long-running operations** are in v0.1.
- **D9, credit.** `:author` is Claude (Anthropic) and `:maintainer` is "the
  Phoeron" Colin J.E. Lupton. The README's credits say what each did; Colin's
  part is the repository and design notes of 2022, the requirements and the
  design decisions. LICENSE names both, as in cl-dmrg, with the years 2022 to
  2026. Files that Colin wrote keep his name in their header, and each file's
  notice gives the years of its own commits.
- **API documentation in `docs/` and a cl-falsify suite in `tests/`**, from the
  first milestone on.
- **Bishop's robust programming**, strictly, shown with cl-falsify and said in
  the README. The pitch's "Robust programming" has the rules.

## Proposed decisions

**Proposed; approved by merging this pull request.** Colin has not stated these
himself. Each can be changed by a comment before the merge, or later by a word
before the milestone it is needed for.

- **D2, the other dependencies** (before M1).
  - uri-template: replace it with the library's own template object. The library
    hands placeholders to the Lisp reader, so it can't be given text from a
    specification.
  - serapeum: leave it out until something needs it. It costs no Lisp that
    Dexador doesn't cost already, so keeping it does no harm.
  - json-mop: drop it. It can't tell null from absent.
  - simple-config can't return a secret as it stands, so some secrets have to be
    refused. A small option there would cure it. Offering it to its author is a
    public post, so it waits for Colin's own yes and isn't covered by the merge.
- **D3, what an operation returns** (before M3). The README leaves open
  whether a response wraps everything or is only the body. Proposed: both,
  as two values: the body, then the response object.
- **D4, null, false and absent** (before M2). Proposed: `:null`, `nil` and
  an unbound slot.
- **D5, operation names** (before M4). `Books_Get` can become `books-get`, in
  the specification's order, or `get-books`, verb first. Proposed:
  `books-get`. It needs no guess about which word is the verb, and an API's
  operations sort by what they act on. Verb first reads more like English.
- **D6, details** (before M6). Proposed: a host that the user adds gets no
  credentials unless the user says so; HTTPS only, unless the user sets an HTTP
  address; no guess when a specification names no host.
- **D8, layout** (before M1). Proposed: move `package.lisp` and
  `protocol-omega.lisp` into `src/`; keep the package `protocol-omega`, its
  nickname `omega` and all five exports: `service`, `session`,
  `request-object`, `response-object` and `defrequest`; add packages under
  `protocol-omega/` for the layers, and the systems
  `protocol-omega/generator` and `protocol-omega/test`. The generator is a
  system of its own because a client needs only the runtime.
- **D10, what a long-running request returns** (before M6). Proposed: an
  `operation` object at once, and `wait` for the result. The other way, a call
  that blocks until the work is done, is shorter to write, but could hold a
  program for an hour without a word. `(wait (books-import ...))` is the short
  form with the proposed way.
- **D11, credentials in an inspected request** (before M6). Proposed: printing
  never shows them, readers give `[credential]` in their place, and
  `:credentials t` gives exactly what was sent.
- **D12, faults in writing JSON** (before M6). shasht writes some numbers wrong
  on ABCL and some rare characters wrong on CCL. Proposed: read back what it
  wrote, and signal an error if it isn't the same. The cure is a small change in
  shasht. Offering it is a public post, so it waits for Colin's own yes and
  isn't covered by the merge.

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
- **Robust programming**, after Bishop, for every export of a milestone. The
  pull request lists them with the tests for each principle:
  - *Paranoia:* drawn hostile input at each entry, and stand-ins that lie for
    the other libraries and the clock.
  - *Stupidity:* drawn wrong arguments, with `expect-signals` for the documented
    condition, and a test of each restart.
  - *Dangerous implements:* change what each reader returned, and what was
    passed in, then read and send again. cl-falsify has no tool for this yet, so
    these are written by hand after the pattern in its README.
  - *Can't happen:* each internal check shown to fire, by a fault put into a
    copy, at `safety 0` in the caller's settings as well.
  - The README's section on it is brought up to date, and claims only what
    these tests show.
- Each library that this one depends on is called from exactly one source file.
- CI on Linux, one job for each Lisp, each showing its own result: SBCL, CCL,
  ECL and ABCL, from their latest binary releases, on Ubuntu 24.04. SBCL's
  checksum is verified, and only SBCL must pass. It runs when Lisp source, a
  system definition or the workflow changes, on push and pull request, and by
  hand. Clasp, CLISP and CMUCL have no job, because Dexador doesn't load there;
  the pitch's "Portability" has each cause. Clasp's job is added when a Clasp
  release has the function that cffi calls.
- After a run, one GitHub issue for each implementation that fails, with the
  log lines and the cause. A bug here is fixed on the pull request that showed
  it. If a dependency is the cause, that Lisp's job is dropped, and the README
  and the pull request say so.
- Each milestone lists what may behave differently on LispWorks 8.1 for
  Windows.
- **Documentation and tests are part of each feature**, not a later step. A
  feature is done when each symbol it exports has its entry in `docs/` and its
  tests in `tests/`. M7 checks both; it doesn't write them.

## M1. Bring the repository up to standard

What is here, against those standards. Nothing in this table has been changed.

| Now | Change | Why |
| --- | --- | --- |
| `.asd`: eight dependencies | closer-mop, alexandria, dexador and simple-config stay; shasht, babel, cl-base64 and quri come; yason goes; the other three as D2 decides | See the pitch's table |
| `.asd`: no tests, no `:in-order-to` | Add `protocol-omega/test` on cl-falsify | There are none |
| `.asd`: `:author` only | `:author` and `:maintainer`, as decided in D9; `:mailto` stays | Credit for each one's own work |
| `.asd`: defines a package for itself; names systems by symbol | Plain `defsystem` with strings, as in hyperlattices | Fewer packages, one style |
| `package.lisp` exports five names, none defined | Each is defined by the milestone that brings it, and listed as planned until then | Every exported symbol must be tested |
| Sources at top level | As D8 decides | As in hyperlattices |
| File headers with `;;` | `;;;;` | Style guide |
| No CI | Add the workflow | Standard |
| `docs/` with the hacker theme, and `README.md` as its page | The minimal theme through `remote_theme`, with `index.md` | hyperlattices, cl-structural-diff, open-blackfire and cl-dmrg all use it |
| No changelog | Add one, starting at 0.0.1 | Standard |
| README without tested Lisps or credits | Add both. The 2022 notes stay | Standard |
| LICENSE: MIT, 2022, one name | As decided in D9 | Copyright of the new work |
| VERSION 0.0.1 | 0.0.2 for this milestone, 0.1.0 at the release | SemVer 2 |
| `FUNDING.yml`, `.gitignore`, history | No change | In order |

### F1.1 System and packages

- Apply D1, D2, D8 and D9 to the system definition, the packages, the headers
  and LICENSE.
- Define the condition hierarchy: a located error that carries the file and
  the JSON Pointer, `invalid-argument`, `invalid-definition` and
  `internal-error`; and the functions that check arguments, used by every
  export.

### F1.2 Tests and continuous integration

- Set up `tests/` and `protocol-omega/test`, a runner that exits non-zero on
  failure, and the sb-cover script.
- Add the workflow. cl-falsify is checked out from GitHub until Quicklisp's
  dist has it.
- Test the rule of one file for each dependency by reading the sources, and
  show that the test can fail.
- List each implementation, version and result in the README.
- Add the README's section on robust programming: the four principles, and what
  the tests show so far.

### F1.3 Documentation

- Change the theme and add the landing page, with links to the three plan
  documents.
- Set up the API documentation in `docs/`: one page for each part of the
  library, one entry for each exported symbol, with its arguments, values,
  conditions and an example. Start with the conditions.
- A script in Common Lisp that fails when an exported symbol has no entry, an
  entry has no symbol, or the lambda list in an entry isn't the real one. CI
  runs it on SBCL.

## M2. From text to typed objects

### F2.1 Safe JSON

- `src/json.lisp`, the only file that calls shasht, and `src/text.lisp`, the only
  one that calls babel and cl-base64.
- The guard: one pass that counts and builds nothing, for depth, string length,
  number of values, digits, exponents, broken escapes, and characters that
  can't stand outside a string.
- Reading with shasht: numbers exact, objects as association lists, one value and
  nothing after it, its depth limit as a second check. Then the check for
  duplicate keys, and a located error in place of each of shasht's.
- The nearest double to an exact number, by integer arithmetic.
- Writing with shasht, reading back, and an error if the two differ.
- Set the default limits well above the largest seen in Azure's files: 4.6
  million characters, depth 20, 58,735 characters in a string, 89,707 values, 19
  digits and an exponent of 12. A number may have 400 digits and an exponent
  of 400, which covers every double as programs print them.
- Test each limit at its value and one past it, and very deep input, on every
  Lisp. `1e999999999` and 400,000 digits must be refused at once.
- Test that the guard and shasht agree: whatever text is drawn, no number, string
  or depth past a limit reaches shasht.
- Test on every Lisp that `:float-format 'rational` is exact, since shasht
  doesn't document it, and that the nearest double is right, by comparing with
  exact arithmetic: random decimals, the edges of the range, the smallest
  doubles, and halfway cases.
- Test every character that the Lisp has, written and read back: the same, or an
  error. On ABCL, one above U+FFFF is always an error.
- Known answers: the public [JSON parsing test suite][jts], under the MIT
  License, with its credit. Every text that must be refused is refused. Those
  that must be accepted are, but for two with a key twice and, on ABCL, nine
  with characters it doesn't have.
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
  `x-ms-long-running-operation` and its options, `x-ms-parameterized-host`,
  `x-ms-enum`, `x-ms-discriminator-value`, `x-ms-client-name`, `x-nullable`,
  `x-ms-parameter-location`, `x-ms-error-response` and
  `x-ms-skip-url-encoding`.
- Known answers from the examples in the 2.0 document, and the OpenAPI
  Initiative's eight example specifications.

### F2.4 References

- JSON Pointer (RFC 6901), with its own examples as tests.
- Files below a root, checked on the true name. Test `..`, absolute paths,
  symbolic links, and Windows forms such as drive letters and backslashes.
- Refusing web addresses, and the function a caller may pass instead.
- Cycles through properties, and an error for a reference that leads only to
  itself.

### F2.5 OpenAPI 3.0

- The table for 3.0: `components`, `requestBody`, `content`, `servers` with
  their variables, at all three levels, and `nullable`.
- Test that one API written in 2.0 and in 3.0 gives the same model: the
  Bookshop, written twice by hand, and `petstore-expanded` from the OpenAPI
  Initiative, whose two versions agree but for a left-out `"type": "object"`.
- Its six example specifications for 3.0. Callbacks and links are reported as
  left out.

## M3. The interface

What people write by hand and the generator writes for them. It comes before
the generator, so that the generator has a finished language to write in.

### F3.1 URI templates

- The class, the parser and the expansion of RFC 6570, all four levels, with
  quri for percent-encoding.
- Calls that check their arguments, by keyword or string.
- Known answers from the RFC's public examples, wrong ones included, with their
  license and credit. Known limit: a prefix cuts by the Lisp's characters, so
  on ABCL it can cut a character beyond 16 bits in two; make that an error.
- Test as properties: every result holds only characters that a URI may have; a
  value never adds a `/`, `?` or `#` where the operator doesn't allow one; no
  package gains a symbol.

### F3.2 Requests and their definer

- `src/requests.lisp`: the class `request-object`, `defrequest`,
  `call-request`, `find-request`, `transmit` and the method that calls Dexador.
- The checks of every part of the form, and `invalid-definition`. A name of the
  library or of `cl`, or one that something else has taken, is refused at
  expansion and again at load time.
- The lambda list and docstring made from the description.
- Test on every Lisp in CI: calls, `funcall`, inspection, wrapping by methods,
  defining again, tracing, loading from a fasl, no warning at compile time for
  a call before or after the definition, and a warning or error for a wrong
  one.

### F3.3 Services and sessions

- `defservice`, with a base address that may be a template.
- Sessions: the base address and where it comes from, values for its
  variables, more hosts, and the error when there is none. Readers only: a
  session never changes.

### F3.4 Attacks on the definers

- By cl-falsify generators: a Lisp form with a side effect put into each
  place of valid forms, one at a time; wrong types, improper and circular
  lists, symbols of `common-lisp`, lambda list keywords, and names twice.
- For each case, one of two results: `invalid-definition`, or an expansion in
  which every operator is on the library's list and everything from the form is
  a checked name or quoted data. The checker shares no code with the expander.
- The same in a package that uses `protocol-omega`, and in one that imports
  single symbols of it: no form can define a name of the library, of `cl` or
  of any function, macro or class that isn't a request or service.
- Show that these tests can fail, by faults put into a copy of the expander on
  purpose.

## M4. From typed objects to a library

### F4.1 Model and names

- The model shared by all versions, and the choice of operations by tag, name
  or path, with unreached schemas left out.
- The mapping from names to Lisp names, collisions, reserved names, and the
  caller's table of names.
- Test as properties: every name maps to letters, digits and hyphens; no two
  things in one client share a name, nor do two slots along one line of
  superclasses; the result doesn't depend on the order of
  the input.

### F4.2 Schemas

- Classes, superclasses from `allOf`, copying where precedence can't be
  reconciled, discriminators, maps, `oneOf` and `anyOf`.

### F4.3 Forms, files and libraries

- One function for each kind of definition, from the model to a form. Services
  and requests become `defservice` and `defrequest` forms.
- The layout, and printing under fixed printer settings, in UTF-8 with line
  feeds.
- Reading back with `*read-eval*` off, and comparing.
- The library's files: system definition, package, service, schemas, requests
  and README. All are finished in a temporary directory before any is put in
  place. An existing file that this library didn't write is never replaced.
- Test that the output is the same, byte for byte, on every Lisp in CI.

### F4.4 Attacks on the trust boundary

These tests exist to falsify the guarantee in the pitch.

- An independent checker that reads every file of a generated library and
  accepts only the fixed operators, the client's own symbols, the exported
  runtime symbols that the library uses, and literals. It shares no code with
  the generator.
- The same checker reads the forms after the definers are expanded, against
  F3.4's list.
- **Nothing of the library changes.** Before and after each hostile
  specification is generated, compiled and loaded, compare every function,
  macro, class, variable and method of the library and of the packages it
  depends on. They must be the same, but for methods of `schema-properties` on
  the client's own classes, and its new subclasses. The specifications include
  operations and schemas with the name of every exported symbol. Show that the
  comparison notices a function redefined on purpose.
- The README's text can't become a link, an image or HTML.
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

## M5. The first clients

### F5.1 Generator interface

- One function that writes a library and one that returns its forms, and the
  report of what was left out.

### F5.2 The batch tool

- The function over many specifications: directories, lists and manifests, the
  choice of services and versions, shards, and the summary report as text and
  JSON. The script that calls it.
- Test: one specification that fails among several leaves the others written
  and its own old output untouched; a second run changes no file; the order of
  the input and the number of shards don't change the output; a file that a
  person wrote is never touched.

### F5.3 Examples in CI

- Commit a small set of specifications with their generated libraries: the
  Bookshop in both versions, `petstore-expanded` in both, `petstore-separate`
  for references across files, `uspto` for a host with variables, and Azure's
  `planetarycomputer.json` for polling, paging and nullable fields. Each with
  its source, commit, license and credit.
- CI generates them again, compares them with the committed ones, compiles and
  loads them without a warning, and calls every request against a transport
  that answers from memory.
- For the Bookshop and one pet store, the expected files are written by hand
  from the specification, before the generator can make them. The committed
  output of the others shows only that something changed.

### F5.4 All of Azure

- Run the batch tool over Azure's files at a fixed commit, by hand and not in
  CI, and compile a sample of the output.
- Record how many of the 16,510 files parse, generate and compile, why the
  others don't, and the time and memory it took, with one process and with
  four.

### F5.5 Reading a client

- Test the mechanical criteria under "What idiomatic means here" in the pitch.
- Colin reads a generated client and says what a person would have written
  differently. Naming rules can still change here without breaking anyone.

## M6. The runtime

Until here, requests are answered from memory. This milestone fills in the
rest.

### F6.1 Objects and JSON

- Classes to JSON and back, by `schema-properties` and F2.1: null, false and
  absent, unknown properties, discriminators.
- Test the round trip as a property over random values of random schemas.
- Test that no key of an answer is ever interned, with keys such as `<>"'&`.

### F6.2 Sending

- Path, query and header values: arrays in each `collectionFormat`, booleans
  and numbers, through F3.1's templates. A number's text comes from F2.1, with
  the same check.
- The class `http-request`: the snapshot, its readers, the marks for
  credentials, and `prepare-request`.
- The method of `transmit` that calls Dexador, with its redirects off and a
  limit on the size of an answer. The library sets every header that Dexador
  would add.
- Test on Linux with a small server on the same machine that records the bytes
  it receives: they must be what the snapshot says, header for header.
- Test that `prepare-request` opens no connection and gives the same object as
  a real call.

### F6.3 Responses and conditions

- The class `response-object`, its `http-request`, and the history of
  redirects. An error and an operation lead to theirs.
- Choice of class by status, `default`, two values, the `service-error`
  hierarchy, and restarts.
- Limits on what is read from a server.

### F6.4 Credentials

- API key, basic and bearer, from a string or a function. Test that no
  credential appears in printed objects, conditions or logs, nor in what a
  reader returns unless `:credentials t` is given; and that with it, the value
  is exactly the one sent.
- `config-credential`, on simple-config. Test as a property: for any line of
  text as a secret, the result is that text exactly, or an error that doesn't
  show it. Known cases: `#`, only digits, a leading colon, `false`, commas, an
  empty value, `=`, and spaces at the ends.
- Documentation of where such files go on Linux and Windows, and how to
  restrict who reads them.

### F6.5 Pinned hosts

- The check before each connection, wherever an address comes from, and the
  condition that names the address and who asked for it.
- Redirects followed by the library, with the same check for each hop.
- Test with a transport that records every host it is asked for: a redirect, a
  next link, each polling address and the final result's, a server named for
  one operation, a user name in an address, a different port, a different
  scheme, and hosts that differ only in letter case, a final dot or non-ASCII
  letters.
- Test that neither a specification, a generated file nor an answer can add a
  host, and that a host the user adds gets no credentials unless told.

### F6.6 Paging

- Functions over pages and over items, following `x-ms-pageable`, with a limit
  on the number of pages and an error when a link repeats.

### F6.7 Long-running operations

- The `operation` object, its status, one question at a time, `wait`,
  `stop-waiting`, the limits, and the conditions for failure, cancelling and
  time.
- The three ways to ask (status address, `Location`, the resource itself), and
  the rules for the final result, as the pitch lists them.
- `Retry-After` in seconds and as a date, kept between a least and a most.
- Test with a scripted server in memory and a clock of its own, so that no test
  sleeps: every method with every `final-state-via` and with none; no header at
  all; a new `Location` on the way; an unknown status; a status that never
  ends; a server that asks for a wait of zero or of a year; `Failed` and
  `Canceled` with and without an error; and a polling address on another host.
- Test as a property that for any script of answers `wait` ends within its
  limits.

### F6.8 A live check

- A script, by hand only and never in CI, that generates clients from the two
  public pet stores' own documents and makes read calls. The second store
  names no host, so the script supplies it. It checks that answers decode, and
  asserts nothing about the data, which anyone can change.

## M7. Documentation, review and first release

### F7.1 Documentation

- README with a worked example, tested Lisps and credits.
- In `docs/`: quick start, examples, a guide to the batch tool, and a page on
  the trust boundary: what is guaranteed and what isn't.
- Check that the API documentation is complete and true, page by page.

### F7.2 Full code review

- Go through every export and ask Bishop's four questions of it. Record the
  answer and the test for each in a table in `docs/`.
- Review the whole library for correctness, portability, declarations, safety
  and system definition. Fix what it finds.

### F7.3 Release

- Confirm branch coverage, or list each branch not reached with the reason.
- Set the version to 0.1.0. Colin merges, tags and releases.

[jts]: https://github.com/nst/JSONTestSuite/tree/1ef36fa01286573e846ac449e8683f8833c5b26a
[llthw]: https://github.com/thephoeron/LLTHW/blob/469f87c/book/1-01-07-style-guide.md
