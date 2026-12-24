# Novelty survey: PROTOCOL-OMEGA

Date: 2026-12-24 · Goes with [PITCH.md](PITCH.md) and [BUILD-PLAN.md](BUILD-PLAN.md)
Author: Claude (Anthropic) · Orchestrator: "the Phoeron" Colin J.E. Lupton

## Summary

**Prior art already does much of this.** Generating a Common Lisp client from
an OpenAPI or Swagger file is not new. Five projects do it:
[openapi-generator][kg], [openapi2cl][oc], [cl-swagger-codegen][cs],
[juniper][ju] and [cl-rest-server][rs]. Two more generate Lisp clients from
other vendors' API models at a large scale ([pira][pi] with
[smithy-lisp][sm], and [aws-sdk-lisp][aw]). openapi-generator is the closest:
it turns a specification into a loadable ASDF system in one call.

What none of the client generators read here does, as far as this survey can
tell:

- treat the specification as hostile input all the way through, so that none
  of its text is given to `READ`, to `EVAL`, to a source template or to the
  package system without a check (see "Where text from a specification goes");
- read Swagger 2.0 offline and with what Azure's files need. openapi-generator
  sends 2.0 files to an online converter. Of the three that read 2.0
  themselves, only juniper follows a reference to another document, by
  fetching its address. Code for paging or long-running operations was found
  in none of the five clients;
- generate a CLOS class for each schema. openapi-generator lists that as a
  possible future improvement, and the three that read 2.0 pass JSON data
  through as hash
  tables or lists;
- dispatch responses by HTTP status to a class or a condition.

This is a **metadata survey**. It searched names, descriptions and code-search
hits, then read the README and the source of the closest candidates. Name and
description matching can miss a feature buried in a larger library. Nothing
was loaded or run, so what a project does is what its source and README say.

## What was searched

- **Quickdocs** (`https://quickdocs.org/-/search?q=`): openapi, swagger,
  rest-client, api client, azure, json-schema, jsonschema, oauth. Relevant
  hits: cl-openapi-parser, cl-swagger-codegen, cl-azure, json-schema,
  cl-json-schema.
- **Quicklisp** dist 2026-11-29, `systems.txt` by name: openapi, swagger,
  azure, openrpc, raml, wadl, json-schema. Relevant systems: `openapi-parser`,
  `cl-swagger`, `cl-azure`, `openrpc-client`.
- **Ultralisp**, single words (openapi, swagger, azure, openrpc), and the
  release index of dist 20261224153500. Relevant projects:
  openapi-generator, openapi2cl, cl-swagger-codegen, cl-rest-server, apispec,
  pira, smithy-lisp, 40ants/openrpc.
- **GitHub code search**, Common Lisp: openapi (268 hits, the first 59 looked
  at), swagger (117, 59 looked at), operationId (65, 59), "x-ms-" (88, 59),
  "management.azure.com" (0), and `.asd` files naming openapi (19) or
  swagger (3).
- **GitHub repository search** answered HTTP 502 to all three queries, so a
  repository that code search doesn't index could be missed.
- **Web:** Common Lisp with OpenAPI, Swagger and client generator.

Not read: [Symbolics/openapi](https://github.com/Symbolics/openapi) appears in
web search as a fork of cl-swagger-codegen by SIFT, LLC, but it can't be cloned
without an account, so it is probably no longer public.
openapi-generator was read at its GitHub mirror, commit 7c3842a of 2024-12-01.
Its README names another repository as the main one, which was not read.

## Client generators in Common Lisp

| Project | Last commit | License | Reads | Makes | Dist |
| --- | --- | --- | --- | --- | --- |
| [openapi-generator][kg] | 2024-12-01 | AGPL-3.0-or-later | 3.0 and 3.1 in JSON; 2.0 and YAML through converter.swagger.io | An ASDF system of functions. JSON objects as hash tables. Paging, long-running operations and response classes not found | Ultralisp |
| [openapi2cl][oc] | 2021-03-16 | GPL-3.0 | 2.0, JSON and YAML | One client class with a method for each operation, as files or as lists | Ultralisp |
| [cl-swagger-codegen][cs] | 2018-05-02 | BSD-2-Clause | 2.0, `get` and `post` only | A file of functions from Mustache templates | Quicklisp |
| [juniper][ju] | 2021-05-03 | MIT | 2.0 in JSON | Functions, by macros at compile time | neither |
| [cl-rest-server][rs] | 2025-01-18 | MIT | 3.x | A definition for its own server library, whose macros also make client functions | Ultralisp |

Facts from the sources that bear on the design:

- **openapi-generator:** the systems it writes depend on `openapi-generator`
  itself at run time ([openapi-generator.lisp:254][kg-dep]).
  Loading it reads a list from apis.guru, over the network the first time
  ([collections.lisp][kg-net]). It resolves a reference to another file only
  when the reference starts with a dot, and it copies the referenced JSON into
  place ([parser.lisp, `dereference`][kg-ref]). Its README calls it alpha and
  asks users to review a specification from an untrusted source first,
  because of code injection.
- **openapi2cl:** references are resolved in `securityDefinitions` only
  ([core.lisp, `resolve-object`][oc-ref]). Azure's files put references in
  most operations' parameters.
- **cl-swagger-codegen:** a status other than 200 is printed to standard
  output and `NIL` is returned ([code-gen.lisp][cs-rest]).

The AGPL and GPL projects are named here as prior art only. protocol-omega is
MIT, so none of their code can be copied into it.

## Where text from a specification goes

For each project, the places where text from the input reaches `READ`,
`EVAL`, `INTERN`, a source template or a macro expansion. The links go to the
lines read. This is a reading of the source, not a test of an attack.

| Project | `INTERN` | `READ`, `EVAL` or load | Template or macro |
| --- | --- | --- | --- |
| openapi-generator | Parameter names into the current package ([function-generation.lisp:129][kg1]); a schema's `type` strings into `COMMON-LISP` ([:227 to :231][kg2], [:257 to :261][kg2b]) | Forms that hold those names are printed and read back with `READ-FROM-STRING` ([:224][kg2], [:249][kg2b]); the file is loaded by default ([openapi-generator.lisp:280][kg3]); `generate-client` calls `EVAL` ([:98][kg4]) | `%generate-client` puts the generated code in its expansion ([:83][kg4]) |
| openapi2cl | Names into the current package ([core.lisp:137][oc1]); the HTTP method into `KEYWORD` ([:454][oc2]) | none found; forms are written with `~s` ([:93][oc3]) | none |
| cl-swagger-codegen | none found | none found; the user loads the file | Path, description and method are joined into source text by Mustache ([code-gen.lisp:99 to :123][cs1]), which escapes for HTML, not for Lisp |
| juniper | Reference paths into `KEYWORD` ([juniper.lisp:63][ju1]); names into the current package ([:35][ju2], [:149][ju3]) | `EVAL` is applied to the macro's argument, which is the user's, not the specification's ([:239][ju4]) | The whole client is a macro expansion ([:223][ju4]) |
| cl-rest-server | Names into the current package ([openapi.lisp:30][rs1]), types into `KEYWORD` ([:120][rs2]) | none found | `define-api-from-spec` expands into its own `define-api` ([:131][rs3]) |
| [eve-gate](https://github.com/fade/eve-gate) (AGPL-3.0, one API) | Names into its own package ([templates.lisp:71][eg1]) and `KEYWORD` ([schema-parser.lisp:369][eg2]) | none found for the specification. `READ-FROM-STRING` is used on parameter values that a caller passes ([validation.lisp:367][eg3]) | Forms are pretty-printed to files ([templates.lisp:636][eg4]) |
| smithy-lisp, for pira | Shape names ([utils.lisp:27][sm1]), enumeration values into `KEYWORD` ([codegen.lisp:78][sm2]) | none found | Its input is Amazon's own published models |

Readers and runtime interpreters, which write no code:

| Project | What it is | Text from the specification |
| --- | --- | --- |
| [tungsten-openapi][tu] (ISC, 2024-06-23) | Calls operations of an OpenAPI 3 document at run time, by name, with no generated code. Picks the response by its status. SBCL and CCL only, by its README | Interns property names ([schemas.lisp:184][tu1]) |
| [openapi-parser][op] (MIT, 2023-06-04, Quicklisp) | Parser and validator for 3.0.1 and 3.1.0, with typed objects and located errors | No interning of names from the document found |
| [cl-sdk openapi][ck] (Unlicense, 2026-05-09) | Parser for 3.0 into typed objects | None found |
| [apispec][as] (BSD-3-Clause, 2024-01-17, Ultralisp) | Checks a server's requests and responses against OpenAPI 3 | None found; not read in full |
| [openapi-protocol][ep] (MIT, 2026-12-09) | Writes OpenAPI 3 documents from a server's routes | Not applicable: it writes them |

**A layer of typed objects is not new either.** openapi-parser and cl-sdk's
library both turn parsed data into typed objects before anything else happens,
which is the second layer this plan asks for. Neither reads 2.0, and neither
generates code. openapi-generator also makes CLOS objects from a 3.x document
before it generates. What the plan adds there is that nothing else reaches the
generated code, and that the result is checked. openapi-parser knows two exact versions, 3.0.1 and 3.1.0
([schema-base.lisp:200][op1]), and reads YAML through the C library libyaml.

Other near hits:

- **[cl-azure](https://github.com/RobBlackwell/cl-azure)** (Quicklisp,
  2016-07-28): a hand-written client for Azure storage and management as they
  were then. No other Common Lisp code naming Azure's resource manager host
  was found.
- **[40ants/openrpc](https://github.com/40ants/openrpc)** (Quicklisp): makes
  CLOS clients from OpenRPC, a different description format for JSON-RPC.
- **pira:** one ASDF system for each AWS service, 414 generated files. It
  shows that a large set of generated clients can be split so that a user
  loads only what is needed.

## Generators in other languages

Read from their documentation on 2026-12-24 or from the date given by the
fetched copy; none was run.

- **[Kiota][ki]** (Microsoft): parses OpenAPI 2 and 3 into a document model,
  turns that into a code model that knows no target language, and only then
  writes source. Generated code calls a small set of abstractions, not an
  HTTP library. A path filter is applied before generation, to keep clients
  small. This plan has the same layers and the same split at run time.
- **AutoRest and TypeSpec** (Azure): the
  [AutoRest extensions][ar] define the `x-ms-` fields. Azure's repository now
  says that [TypeSpec is the source][az-ts] and generates the OpenAPI 2.0
  files, and that [new API versions must be written in TypeSpec][az-req]. The
  published 2.0 files remain what a tool without a TypeSpec compiler can read.
- **[progenitor][pg]** (Rust): the same generator can be used as a macro, as a
  build step or to write a separate crate. Its README notes that the macro
  hides the generated code. It reads 3.0.x only.
- **[Martian][ma]** (Clojure): no generated code; it reads the description at
  run time and checks parameters against it. The choice Lisp programmers may
  expect. It means that every program that uses it must also trust the
  description each time it starts.

**Injection through specifications has happened elsewhere**, several times:

- [CVE-2016-5641][cve1]: path keys, `info.title`, `info.description` and
  definition descriptions, into JavaScript, Java, PHP and Ruby.
- [GHSA-rjwr-m7qx-3fjr][cve2] in oapi-codegen (Go), before 2.7.1: a line break
  in a server description ended a generated comment.
- [CVE-2026-105801][cve3] in openapi-python-client, before 0.29.1.

In the first two, the cause named is text placed in source code without
regard to where it lands. The build plan has a test for each.

## Naming check

No other library called protocol-omega was found on Quickdocs, Ultralisp or in
Quicklisp. The package nickname `omega` is short and global, so it could clash
with someone else's; it stays, because it is existing design.

## What this changes in the pitch

- The pitch doesn't claim that generating clients from OpenAPI is new in
  Common Lisp.
- What it adds is the trust boundary, native Swagger 2.0, CLOS classes with
  dispatch by status, and output that is portable and reviewable.
- Swagger 2.0 is a first-class input, not a conversion step.

[kg]: https://github.com/kilianmh/openapi-generator/tree/7c3842a6ed36ba2796dcd35fd1d65d488eecf749
[kg1]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/function-generation.lisp#L129
[kg2]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/function-generation.lisp#L224-L231
[kg2b]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/function-generation.lisp#L249-L261
[kg3]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/openapi-generator.lisp#L280
[kg4]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/openapi-generator.lisp#L83-L105
[kg-dep]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/openapi-generator.lisp#L254
[kg-net]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/collections.lisp#L60-L86
[kg-ref]: https://github.com/kilianmh/openapi-generator/blob/7c3842a6ed36ba2796dcd35fd1d65d488eecf749/code/parser.lisp#L115-L188
[oc]: https://github.com/kat-co/openapi2cl/tree/55140856bcc8bbca26b4dbb2635d41fbce0fc575
[oc1]: https://github.com/kat-co/openapi2cl/blob/55140856bcc8bbca26b4dbb2635d41fbce0fc575/core.lisp#L137-L141
[oc2]: https://github.com/kat-co/openapi2cl/blob/55140856bcc8bbca26b4dbb2635d41fbce0fc575/core.lisp#L454
[oc3]: https://github.com/kat-co/openapi2cl/blob/55140856bcc8bbca26b4dbb2635d41fbce0fc575/core.lisp#L93-L108
[oc-ref]: https://github.com/kat-co/openapi2cl/blob/55140856bcc8bbca26b4dbb2635d41fbce0fc575/core.lisp#L123-L131
[cs]: https://github.com/incjung/cl-swagger-codegen/tree/23bd1d2e895cccb5a87b5a2a2798e404798e1527
[cs1]: https://github.com/incjung/cl-swagger-codegen/blob/23bd1d2e895cccb5a87b5a2a2798e404798e1527/code-gen.lisp#L99-L123
[cs-rest]: https://github.com/incjung/cl-swagger-codegen/blob/23bd1d2e895cccb5a87b5a2a2798e404798e1527/code-gen.lisp#L83-L97
[ju]: https://github.com/Tevo45/juniper/tree/86a4e4299e59c881524fb56bd3476ba8f3591a76
[ju1]: https://github.com/Tevo45/juniper/blob/86a4e4299e59c881524fb56bd3476ba8f3591a76/juniper.lisp#L63
[ju2]: https://github.com/Tevo45/juniper/blob/86a4e4299e59c881524fb56bd3476ba8f3591a76/juniper.lisp#L35
[ju3]: https://github.com/Tevo45/juniper/blob/86a4e4299e59c881524fb56bd3476ba8f3591a76/juniper.lisp#L149
[ju4]: https://github.com/Tevo45/juniper/blob/86a4e4299e59c881524fb56bd3476ba8f3591a76/juniper.lisp#L217-L252
[rs]: https://github.com/mmontone/cl-rest-server/tree/1eec95480e36a0ee1e1666d32d0643d2da9a1b17
[rs1]: https://github.com/mmontone/cl-rest-server/blob/1eec95480e36a0ee1e1666d32d0643d2da9a1b17/src/openapi.lisp#L30-L32
[rs2]: https://github.com/mmontone/cl-rest-server/blob/1eec95480e36a0ee1e1666d32d0643d2da9a1b17/src/openapi.lisp#L120
[rs3]: https://github.com/mmontone/cl-rest-server/blob/1eec95480e36a0ee1e1666d32d0643d2da9a1b17/src/openapi.lisp#L131
[eg1]: https://github.com/fade/eve-gate/blob/65732ae95658e3eae5d46feeff18a6c7df2501b7/src/api/templates.lisp#L71
[eg2]: https://github.com/fade/eve-gate/blob/65732ae95658e3eae5d46feeff18a6c7df2501b7/src/api/schema-parser.lisp#L369
[eg3]: https://github.com/fade/eve-gate/blob/65732ae95658e3eae5d46feeff18a6c7df2501b7/src/api/validation.lisp#L360-L369
[eg4]: https://github.com/fade/eve-gate/blob/65732ae95658e3eae5d46feeff18a6c7df2501b7/src/api/templates.lisp#L636-L675
[pi]: https://github.com/fukamachi/pira/tree/cef39f84cd00ee2e6049e637d7c8db234ce6efa6
[sm]: https://github.com/fukamachi/smithy-lisp/tree/1c948a1e3b3ddf3fe7ad1a034c9d137ed77e7b38
[sm1]: https://github.com/fukamachi/smithy-lisp/blob/1c948a1e3b3ddf3fe7ad1a034c9d137ed77e7b38/src/utils.lisp#L27
[sm2]: https://github.com/fukamachi/smithy-lisp/blob/1c948a1e3b3ddf3fe7ad1a034c9d137ed77e7b38/src/codegen.lisp#L78
[aw]: https://github.com/pokepay/aws-sdk-lisp/tree/b5ae82b2ebffd665081aad28d6ee8b8d3d7187e2
[tu]: https://github.com/galdor/tungsten/tree/a911db671430c9bdc3e31bdf5582cea0a5cbf4d4/tungsten-openapi
[tu1]: https://github.com/galdor/tungsten/blob/a911db671430c9bdc3e31bdf5582cea0a5cbf4d4/tungsten-openapi/src/schemas.lisp#L182-L184
[op]: https://github.com/pokepay/cl-openapi-parser/tree/5e98e4dd1e5db0ce179b0ed9f6c738c321bf18d6
[op1]: https://github.com/pokepay/cl-openapi-parser/blob/5e98e4dd1e5db0ce179b0ed9f6c738c321bf18d6/schema-base.lisp#L198-L202
[ck]: https://github.com/cl-sdk/io.github.cl-sdk.openapi/tree/d1e4e858e27776d613617c953853b6daeffa5c82
[as]: https://github.com/cxxxr/apispec/tree/99899bc9661ad118222036cf917115e9ee8acce2
[ep]: https://github.com/egao1980/openapi-protocol/tree/34dab57f57abf32cb03d9970d1e98d5c33c0edff
[ki]: https://learn.microsoft.com/openapi/kiota/design
[ar]: https://github.com/Azure/autorest/blob/main/docs/extensions/readme.md
[az-ts]: https://github.com/Azure/azure-rest-api-specs/blob/d49130cc3e6fc86478d425a683e240bca35df2a5/documentation/Getting-started-with-TypeSpec-specifications.md
[az-req]: https://github.com/Azure/azure-rest-api-specs/blob/d49130cc3e6fc86478d425a683e240bca35df2a5/documentation/validation/typespec-requirement.md
[pg]: https://github.com/oxidecomputer/progenitor
[ma]: https://github.com/oliyh/martian
[cve1]: https://www.rapid7.com/blog/post/2016/06/23/r7-2016-06-remote-code-execution-via-swagger-parameter-injection-cve-2016-5641/
[cve2]: https://advisories.gitlab.com/golang/github.com/oapi-codegen/oapi-codegen/v2/GHSA-rjwr-m7qx-3fjr/
[cve3]: https://advisories.gitlab.com/pypi/openapi-python-client/CVE-2026-105801/
