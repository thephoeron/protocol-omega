# Pitch: PROTOCOL-OMEGA — portable, idiomatic Common Lisp clients generated from published OpenAPI specifications, with the specification treated as untrusted data

Date: 2026-12-24 · Status: **proposed; waiting for Colin's approval. No library code yet.**
Author: Claude (Anthropic) · Orchestrator: "the Phoeron" Colin J.E. Lupton

This is the plan for the library in this repository, as a new implementation
from scratch. [SURVEY.md](SURVEY.md) has the prior art and
[BUILD-PLAN.md](BUILD-PLAN.md) the milestones and the open decisions, D1 to
D9.

## The case

Companies publish machine-readable descriptions of their web APIs. A
generator can turn such a description into a client library, so that nobody
writes one by hand. Most languages have generators that do this well enough to
rely on. Common Lisp has five that make clients. None of them was found to cover
what a set like Azure's needs: 249,182 operations in 16,510 specification
files, measured below.

**The goal:** give the library a published OpenAPI or Swagger specification,
and get a Common Lisp client that reads as if a person wrote it, loads on
every implementation the library supports, and was made without any text of
the specification ever being read or run as Lisp.

Three things are asked of it, and each can be tested:

1. **Trustless.** A specification is data from a stranger. See "The trust
   boundary".
2. **Portable.** See "What portable means here".
3. **Idiomatic.** See "What idiomatic means here".

## Premises checked

| Premise | Result | Source or reason |
| --- | --- | --- |
| Azure's published specifications are OpenAPI 3, so Swagger conversion can come second | **Disputed** | 16,478 of 16,510 files are Swagger 2.0, 26 are 3.0.0, two are 3.1.0 and four are 3.2.0. Azure's own guide says "Currently, we only support `OpenAPI Specification 2.0`" ([guide][az-guide]) |
| Azure's Swagger files are its source | **Disputed** | They are generated from TypeSpec, which [new API versions must use][az-req]. The Swagger files are still published, and are what this library reads |
| No Common Lisp library generates clients from OpenAPI | **Disputed** | At least five do; see [SURVEY.md](SURVEY.md) |
| The eight dependencies in the `.asd` load on the seven Lisps used in CI | **Disputed** | Serapeum, dexador and json-mop each fail on two or three. See "Dependencies" |
| The JSON reader in the `.asd`, yason, is safe for untrusted input | **Disputed** | It passes the characters of a number to `READ-FROM-STRING` (`parse.lisp`, line 57), so `[-e]` comes back as a symbol interned in the current package. Run on SBCL 2.6.11 |
| uri-template fits OpenAPI's path templates | **Disputed** | Its `.asd` says it implements "draft version 01" through a reader macro, and its license is LGPL-3.0-or-later |
| Plain `defclass`, `defgeneric` and `defmethod` output is portable | **Verified for one example** | The example below compiled without warnings and loaded on SBCL, CCL, ECL, ABCL, Clasp, CLISP and CMUCL |
| Hostile text can go through the Lisp printer and come back as the same data | **Verified in part** | 20 hostile strings, as docstring and as literal, read back equal with `*read-eval*` off on the same seven Lisps. A small sample |
| Strict parsing won't reject real files | **Verified in part** | No duplicate keys in 16,527 files, and no undefined field in any operation, parameter or schema of the 16,478 Swagger 2.0 files |
| The dependencies and the output work on LispWorks 8.1 for Windows | **Unverified** | No LispWorks here. See "Portability" |

## What Azure's specifications hold

Measured on 2026-12-24 on [azure-rest-api-specs][az] at commit `d49130c`, over
every JSON file under `specification/` except examples: 16,527 files, of which
16,510 are specifications (about 1.04 billion characters). The counts include
every published version of every service, so old versions weigh as much as new
ones. Azure is a public test case here, judged only on these files.

| What | Count | What it asks of the design |
| --- | --- | --- |
| Operations | 249,182 | Generate from a chosen part, never from everything at once |
| References to another file | 737,475 of 1,939,492 | Follow references across files, with cycles; none is a web address |
| `allOf` with one member and own properties | 92,982 of 107,948 | This is inheritance, so it becomes a CLOS superclass |
| `oneOf`, `anyOf` | 1,213 and 4,350, in 31 and 17 files | Rare here, common in OpenAPI 3 elsewhere |
| A `default` response | 222,166 operations | Usually the error; it becomes a condition |
| `x-ms-pageable` | 60,804 operations | Paging belongs in v0.1 |
| `x-ms-long-running-operation` | 69,433 operations | Polling matters; see D7 |
| `x-ms-enum` open to new values | 118,913 of 140,490 | An unknown value must not be an error |
| `x-ms-discriminator-value` | 42,370 schemas | Subclass chosen by a field, with names from the extension |
| `x-nullable` | 39,261 | Null, false and absent must stay apart |
| Security definitions | 15,227 of 15,745 are OAuth 2 implicit | A token from the caller; no sign-in flow in v0.1 |
| Operation names of the form `Group_Verb` | 240,500 | Names follow the specification's own order |
| Two property names that become one Lisp name | 2 schemas | Collisions are real, and rare |
| Largest file | 731 operations; another has 1,199 definitions | Loading time matters |

Swagger 2.0 is therefore a first-class input with its own parser, not a
conversion to OpenAPI 3 done first. OpenAPI 3.0 gets its own parser as well,
and both produce the same model.

**Versions of OpenAPI.** The current releases are 3.0.4, 3.1.2 and 3.2.1
([list][oas]). 3.1 changed schemas to JSON Schema 2020-12. 3.2 adds methods,
a query-string parameter and streamed responses, and
[keeps 3.1 documents valid][oas32].

## The trust boundary

**Requirement:** text from a specification is data. It is never read as Lisp,
never evaluated, and never decides which operator or which package a form
uses. The specification is treated as a small language with a parser of its
own.

### Layers

Each layer may assume only what the layer before it promises, and each either
returns a value or signals a located error: the file, and the JSON Pointer of
the place in it.

1. **Text.** The bytes are decoded as UTF-8, strictly, up to a size limit.
2. **JSON.** An event-by-event JSON reader builds only strings, numbers,
   vectors, tables with string keys, and three fixed markers for true, false
   and null. It makes no symbols. Limits apply to depth, string length and
   the number of values. A duplicate key is an error. *Promise: finite plain
   data.*
3. **Specification parser.** A table says, for each version and each kind of
   object, which fields exist and which parser each field's value goes to. A
   dispatcher walks the data by that table and builds typed objects (CLOS).
   *Promise: every object has a known kind, every field the type its kind
   requires.*
   - A field that the version doesn't define is an error by default. The
     caller can turn it into a warning.
   - `x-` fields are allowed everywhere the version allows them. Those the
     library understands go to a parser of their own. The rest are kept as
     plain data, listed in a report, and never reach the output.
4. **References.** A reference is resolved to a typed object, never to raw
   data.
   - Within a document: allowed.
   - To another file: only below a root directory that the caller gives,
     checked on the true name, so neither `..` nor a symbolic link gets out.
     Azure's files need this: many go six directories up.
   - To a web address: refused, unless the caller passes a function that
     fetches it. The library fetches nothing by itself.
   - A cycle through properties is normal and stays a cycle. A reference that
     leads only to itself is an error.
5. **Model.** One model for every version: services, operations, parameters,
   responses, schemas. Lisp names are chosen here.
6. **Forms.** Lisp forms are built from the model alone, by a fixed set of
   functions, one for each kind of definition. Every operator, and every
   symbol of `common-lisp` or `protocol-omega`, comes from those functions'
   own code.
7. **File.** The forms are printed, read back, and compared before the file
   is put in place.

### What happens at the output

- **Names.** A name from a specification becomes a string over `A` to `Z`,
  `0` to `9` and `-` by a fixed mapping. Any other character separates words
  or becomes its code. Only then does it become a symbol, in a package made
  for this output and empty at the start, so no other package gains a symbol.
- **Collisions and reserved names.** Two names that map to one symbol are told
  apart in a fixed order and reported, and the caller can choose names in a
  table. A function or class that would be named by a symbol of `common-lisp`
  gets a suffix, because defining one has undefined consequences
  ([CLHS 11.1.2.1.2][clhs-cl]). So does a parameter named like a variable or
  constant, such as `t` or `pi`. Slots are checked along the whole line of
  superclasses, since two slots of one name would silently become one.
- **Text for people** (titles, descriptions) goes into docstrings only, as
  printed strings. Control characters, and the characters that reorder
  bidirectional text, are shown as their codes.
- **Text for the wire** (paths, JSON names) goes into string literals only,
  exactly. A line break or a control character there is an error.
- **Comments** hold no text from the specification at all.
- **Paths of files** come from the caller only, never from the specification.
- **Errors and reports** print text from the specification with control
  characters shown as codes, and never use it as a format string, so it can't
  drive a terminal either.
- **A schema's `pattern`** is documentation. It is never compiled or run as a
  regular expression.
- **Reading back.** The finished text is read in a fresh package with
  `*read-eval*` off, and the forms must equal the ones printed.

### What this guarantees, and what it doesn't

**It guarantees** that for any input the generator either stops with a located
error or writes a file in which every operator comes from the library's fixed
list, every other piece of the specification is a string, a number or a symbol
of the client's own package, and reading the file evaluates nothing. Generating
never compiles or loads the output; the caller does that.

**It doesn't guarantee** that the API is honest. A hostile specification can
still name a hostile server, describe an operation as something it isn't, or
ask for data it shouldn't have. It also doesn't cover faults in the Lisp, in
the JSON reader or in the HTTP client. Tests can corroborate the guarantee and
could falsify it; they can't prove it. BUILD-PLAN.md lists them under F3.4.

**Pinned hosts** close part of that gap, as an option the user turns on. A
session can be given the list of hosts it may talk to. A request to any other
host is then refused before a connection is opened, whoever named the host:
the specification, a redirect, the link to a next page or the address of a
long-running operation. The generated file never contains such a list, so a
specification can't widen it. It compares names of hosts, not their network
addresses, so it relies on TLS to show that a host is the one it names. The
defaults are proposed in D6.

Answers from a server are untrusted data too. They go through the same JSON
layer with its limits, and never intern a symbol.

## Design

### Input and output

A small Swagger 2.0 document, written for this pitch:

```json
{
  "swagger": "2.0",
  "info": {"title": "Bookshop", "version": "2026-01-01"},
  "host": "api.bookshop.example",
  "basePath": "/v1",
  "schemes": ["https"],
  "securityDefinitions": {
    "key": {"type": "apiKey", "in": "header", "name": "X-Api-Key"}
  },
  "security": [{"key": []}],
  "paths": {
    "/books/{isbn}": {
      "get": {
        "operationId": "Books_Get",
        "summary": "Get one book.",
        "parameters": [
          {"name": "isbn", "in": "path", "required": true, "type": "string"},
          {"name": "includeReviews", "in": "query", "type": "boolean"}
        ],
        "responses": {
          "200": {"description": "The book.", "schema": {"$ref": "#/definitions/Book"}},
          "default": {"description": "Any failure.", "schema": {"$ref": "#/definitions/Problem"}}
        }
      }
    }
  },
  "definitions": {
    "Item": {
      "type": "object",
      "required": ["price"],
      "properties": {
        "price": {"type": "number"},
        "inStock": {"type": "boolean", "x-nullable": true}
      }
    },
    "Book": {
      "allOf": [{"$ref": "#/definitions/Item"}],
      "properties": {"title": {"type": "string", "description": "The title page's title."}}
    },
    "Problem": {
      "type": "object",
      "properties": {"message": {"type": "string"}}
    }
  }
}
```

The file to be generated from it. It was written by hand for this pitch, then
compiled and loaded against a small stand-in for the runtime:

```lisp
;;;; bookshop.lisp

;;;; Generated by protocol-omega 0.1.0 from a Swagger 2.0 document.
;;;; Generate this file again instead of editing it.

(defpackage #:bookshop
  (:use #:cl)
  (:export #:book
           #:book-title
           #:books-get
           #:bookshop-service
           #:item
           #:item-in-stock
           #:item-price
           #:problem
           #:problem-message))

(in-package #:bookshop)

(defclass bookshop-service (protocol-omega:service)
  ()
  (:default-initargs
   :base-uri "https://api.bookshop.example/v1"
   :security '((:api-key :header "X-Api-Key")))
  (:documentation "Bookshop, version 2026-01-01."))

(defclass item (protocol-omega:schema-object)
  ((price
    :initarg :price
    :accessor item-price
    :documentation "A number. Required.")
   (in-stock
    :initarg :in-stock
    :accessor item-in-stock
    :documentation "A boolean or null."))
  (:documentation "The definition Item."))

(defmethod protocol-omega:schema-properties append ((object item))
  "Slot, name in JSON, type and flags of each property that ITEM adds."
  '((price "price" :number :required)
    (in-stock "inStock" :boolean :nullable)))

(defclass book (item)
  ((title
    :initarg :title
    :accessor book-title
    :documentation "A string. The title page's title."))
  (:documentation "The definition Book."))

(defmethod protocol-omega:schema-properties append ((object book))
  "Slot, name in JSON, type and flags of each property that BOOK adds."
  '((title "title" :string)))

(defclass problem (protocol-omega:schema-object)
  ((message
    :initarg :message
    :accessor problem-message
    :documentation "A string."))
  (:documentation "The definition Problem."))

(defmethod protocol-omega:schema-properties append ((object problem))
  "Slot, name in JSON, type and flags of each property that PROBLEM adds."
  '((message "message" :string)))

(defgeneric books-get (session isbn &key include-reviews)
  (:documentation "Get one book.

GET /books/{isbn}
ISBN is a string. INCLUDE-REVIEWS is a boolean.
Returns a BOOK and the response. Any other status signals SERVICE-ERROR with a PROBLEM."))

(defmethod books-get ((session protocol-omega:session) isbn
                      &key (include-reviews nil include-reviews-p))
  "Send the request over SESSION."
  (protocol-omega:call-operation
   session
   :name 'books-get
   :method :get
   :path "/books/{isbn}"
   :path-parameters (list (list "isbn" isbn :string))
   :query (when include-reviews-p
            (list (list "includeReviews" include-reviews :boolean)))
   :responses '((200 book) (:default problem :error))))

```

Used like this, once the runtime exists:

```lisp
(defparameter *shop*
  (make-instance 'protocol-omega:session
                 :service (make-instance 'bookshop:bookshop-service)
                 :credentials (lambda () (uiop:getenv "BOOKSHOP_KEY"))
                 :allowed-hosts '("api.bookshop.example"))
  "A session that may talk to the bookshop and to no other host.")

(bookshop:book-title (bookshop:books-get *shop* "9780262510875"))
```

### Macros or plain definitions (D1)

The README sketches two definers, `defservice` and `defrequest`. The same two
definitions both ways, the second one following the README (a sketch, not
run):

| | A: plain definitions | B: definers |
| --- | --- | --- |
| Service | `defclass` with `:default-initargs`, as above | `(defservice bookshop-service :base-uri "https://api.bookshop.example/v1" :security ((:api-key :header "X-Api-Key")))` |
| Request | `defgeneric` and `defmethod`, as above | below |

```lisp
(defrequest bookshop-service books-get (:get "/books/{isbn}")
  (:documentation "Get one book.")
  (:parameters
   (isbn :in :path :type :string :required t)
   (include-reviews :in :query :name "includeReviews" :type :boolean))
  (:responses
   (200 'book)
   (:default 'problem :error)))
```

| | A: plain definitions | B: definers |
| --- | --- | --- |
| Generated files | Longer. Nothing to learn, and every tool that knows `defmethod` works on them | About half as long, in a language of the library's own |
| Client written by hand | Each parameter is named three times: in the generic function, the method and the call | Each parameter is named once |
| Trust boundary | Every operator in the file is a standard one, so the check is a short list | The expander becomes a second generator that runs when the user compiles, and it needs the same tests again |
| The rule on definers | Follows it | `defservice` only bundles what `defclass` already accepts. `defrequest` writes a lambda list from data, which is brevity, not a new capability |

**Recommendation: A**, for generated files and for clients written by hand.
In B the saving is real only for hand-written clients, and the generator is
the better answer there, since a short specification is no longer than a short
`defrequest`. It costs repetition in hand-written clients. If B is wanted for
those, it should expand to exactly the forms of A and stay out of generated
files. A would leave the exported name `defrequest` without a use, so D1 also
asks whether to remove that export.

### Schemas

- **Objects** become classes, with plain `standard-class` as their metaclass.
  The JSON name and type of each slot are in a method on `schema-properties`,
  which combines by `append`, so a subclass adds its own and inherits the
  rest.
- **`allOf`** with a reference becomes a superclass, with several references
  several superclasses. If the class precedence lists can't be reconciled,
  the properties are copied instead and the report says so. `allOf` with one
  reference and nothing else is the same type.
- **`discriminator`** picks the subclass when an answer is decoded. An unknown
  value gives the base class.
- **`oneOf` and `anyOf`** without a discriminator: the first alternative whose
  required properties and types fit. If none or several fit, the value stays
  plain data. This is a guess that a specification can defeat, so the report
  lists each place.
- **Enumerations** stay strings, with the allowed values in the documentation.
  Most of Azure's are open to new values, and strings need no interning.
- **Maps** (`additionalProperties`) are hash tables with string keys, so
  a key is never changed. Unknown properties of an object are kept the same
  way.
- **Null and absent** (D4): an absent property is an unbound slot, JSON null is
  `:null`, false is `nil`. A keyword argument is sent only when it is supplied,
  so `:include-reviews nil` sends `false`.

### Requests and responses

- Each operation is a generic function of the session, then the required
  parameters, then the rest as keywords. A user can add methods around it, or
  specialize their own session class.
- An operation returns **two values** (D3): the decoded body, and a
  `response-object` with the status, headers and raw body. This answers the
  question the README leaves open: the wrapper is there for those who want it
  and out of the way of those who don't.
- The status picks the class, exact status first, then a range such as `4XX`,
  then `default`. Success returns; anything else signals a `service-error`
  that holds the decoded error and the response. The choice is made in a
  generic function with the status as an argument, so a user can add a method
  for `(eql 404)`.
- **Paging:** a function calls another on each page or each item, following
  `x-ms-pageable`. The next link comes from the server, so it is untrusted: see
  D6.
- **Credentials** are a string or a function that returns one, set on the
  session. A session never prints them. API keys, basic and bearer
  authentication are in v0.1; OAuth 2 sign-in flows are not.
- **HTTP** goes through one generic function on a transport object. The
  Dexador transport is a system of its own, and tests use a transport that
  answers from memory. Redirects are followed by the library, not the HTTP
  client, so that each hop is checked.

### Files, not load time

The generator writes files, for a person to read, compare and commit. A second
function returns the same forms without writing them, for exploring at the
REPL. Generating while a system loads is left out of v0.1: it would make every
build of a user's program depend on the specification and the generator, and
nobody would have read the code that runs.

### Large specifications

- The caller chooses by tag, by operation name or by path. Schemas that no
  chosen operation reaches are left out.
- One system for each service and API version. Each is complete by itself in
  v0.1, so two services each get their own copy of a shared type.
- A rough measurement with a synthetic client the size of Azure's largest
  counts (731 operations, 1,199 classes), with other work running on the same
  four cores:

| | Functions: compile, load | Generic functions: compile, load |
| --- | --- | --- |
| SBCL 2.6.11 | 14.6 s, 3.6 s | 22.1 s, 5.2 s |
| CCL 1.14 | 25.6 s, 7.7 s | 27.4 s, 12.5 s |
| CMUCL 21f | 49.0 s, 12.2 s | 34.7 s, 15.6 s |

On SBCL and CCL, generic functions took between two fifths and two thirds more
time to load. CLISP took 112 s to compile the functions and didn't finish the
generic functions within the 170 s allowed; ECL, ABCL and Clasp weren't timed.
The extra time is worth it for what they allow, as long as the choice above
keeps clients to the part in use.

## What portable means here

A generated file must:

1. compile with neither warnings nor style warnings, and load, on every Lisp in
   CI that the runtime supports;
2. use only `cl` and exported symbols of `protocol-omega`: no `#+`, no `#.`, no
   double colons;
3. need only the runtime. The generator, the specification and the HTTP client
   are not dependencies of a client;
4. come out byte for byte the same on every Lisp in CI. The standard leaves the
   layout of the pretty printer to each implementation, so the library lays
   out its few kinds of form itself.

## What idiomatic means here

A person who opens a generated file should find:

1. only `defpackage`, `in-package`, `defclass`, `defgeneric` and `defmethod` at
   top level;
2. a docstring on every definition and every slot, as LLTHW's
   [style guide][llthw] asks, and its layout: lower case, hyphens, no tabs, one
   blank line between definitions, closing parentheses together;
3. no symbol that needs vertical bars, and none that hides one of `cl`;
4. inheritance where the specification has it, rather than repeated slots;
5. ordinary calls: required arguments by position, optional ones by keyword,
   multiple values, conditions for errors.

Each of these is a test in the build plan, except that whether a file reads
well needs a person. M4 ends with Colin reading one.

## Portability

Tested on 2026-12-24 by loading each system through Quicklisp (dist
2026-11-29) in a fresh process on x86-64 Linux: SBCL 2.6.11, CCL 1.14, ECL
21.2.1, ABCL 1.9.2, Clasp 3.0.1 (nightly), CLISP 2.49.93+ and CMUCL 21f. These
are the versions hyperlattices' CI installs. "Loads" means only that.

### Dependencies

| System | What it would be for | Loads on | LispWorks 8.1, Windows | Proposal (D2) |
| --- | --- | --- | --- | --- |
| closer-mop | The package uses its `c2cl` | All seven | Its README lists 8.1.1 | Keep |
| alexandria | Small utilities | All seven | Not stated | Keep |
| serapeum | Small utilities | SBCL, CCL, ECL, ABCL. Fails on Clasp, CLISP, CMUCL | Its README names LispWorks | Drop: nothing here needs it |
| dexador | HTTP | SBCL, CCL, ECL, ABCL. Fails on Clasp, CLISP, CMUCL | Not stated. On Windows it uses WinHTTP instead of OpenSSL | Move to a system of its own |
| yason | JSON | All seven | Not stated | Replace with jzon: it hands text to the Lisp reader |
| json-mop | Classes to JSON | SBCL, CCL, ECL, ABCL, Clasp. Fails on CLISP, CMUCL | Not stated | Drop: needs a metaclass, which the design avoids |
| uri-template | URI templates | All seven | Not stated | Drop: LGPL, an old draft, a reader macro |
| simple-config | Reads `key=value` files | All seven | Not stated | Drop: no use for it in this design |
| *jzon* (new) | JSON | SBCL, CCL, ECL, ABCL, Clasp, CLISP. Fails on CMUCL | Its changelog lists LispWorks fixes | Add |

jzon is already there today through json-mop, which depends on it. It has no
call to the Lisp reader that was found in its source, it can report a document
event by event, which layer 2 needs, and it read all 16,527 files. The
repository's own system, as it stands, loads on SBCL, CCL, ECL and ABCL.

With D2 as proposed, the runtime and the generator should load on six of the
seven, all but CMUCL, and the Dexador transport on four. Only the parts were
tested, not the whole, because it doesn't exist yet.

**LispWorks 8.1 for Windows** was not tested at all. Things that may differ
there: WinHTTP through CFFI in the Dexador transport, line endings and the
default external format when files are written and read, the length of paths,
and image delivery, which removes what it thinks is unused. The generated code
names its classes in quoted data, so delivery needs a check.

### Colin's own libraries

- **cl-falsify** for all tests. It loaded on all seven. It has been accepted
  for Quicklisp but isn't in the 2026-11-29 dist, so CI checks it out from
  GitHub, as hyperlattices does.
- **cl-structural-diff**, after v0.1, to show what changed between the clients
  of two API versions as changed definitions rather than changed lines. Also
  accepted for Quicklisp and not yet in the dist. No dependency in v0.1.
- generalized-reference, bit-smasher, cl-isaac, let-over-lambda, hyperlattices
  and BAPHOMET: no definite advantage for v0.1 found. Schema classes are plain
  CLOS classes, so BAPHOMET can treat them as any other.

## Scope of v0.1

- Swagger 2.0 and OpenAPI 3.0, in JSON.
- JSON request and response bodies; path, query and header parameters.
- Classes, inheritance, discriminators, maps, null and absent.
- API key, basic and bearer authentication. Pinned hosts. Paging.
- Files and forms, choice of operations, a report of everything left out.

**Not in v0.1:** YAML, OpenAPI 3.1 and 3.2, polling long-running operations
(D7), forms and file uploads, XML, cookies, callbacks, links, OAuth 2 sign-in,
retries, streaming, and servers. The generator says so for each place where a
specification uses one, and leaves out the operation if it can't work without
it.

## Roadmap after v0.1

The README's aim is the whole of REST work in Common Lisp. These are the steps
from v0.1 towards that, each its own release:

- **v0.2, the rest of Azure's needs:** long-running operations, retries with
  `Retry-After`, `x-ms-parameterized-host`, `x-ms-paths`, form and binary
  bodies, one shared system for common types.
- **v0.3, the rest of OpenAPI:** 3.1 with JSON Schema 2020-12, then 3.2; YAML,
  through a reader in Lisp rather than a C library (nyaml is a candidate, not
  examined); `deepObject` and the other parameter styles.
- **v0.4, signing in:** OAuth 2 client credentials, authorization code with
  PKCE, device flow; token caches.
- **v0.5, long-lived clients:** reports of what changed between two API
  versions, with cl-structural-diff; streaming; a transport on LispWorks' own
  sockets; multi-threaded use stated and tested.
- **v0.6, the other direction:** a specification written from a client's or
  server's CLOS definitions, and server stubs for Snooze, Ningle and the other
  libraries the README lists, so that client and server share one set of
  classes.
- **v1.0:** the API declared stable, after clients for several unrelated public
  APIs have been generated and used.

## Risks

- **Size of the job.** The specification parser is the largest part and is
  needed twice. The table in layer 3 keeps each version's part to data. If v0.1
  grows too big, OpenAPI 3.0 (F2.5) is the first thing to move to v0.2, because
  Azure doesn't need it.
- **Real files break rules.** Azure's are checked before they are published;
  other vendors' may not be. The strict default may refuse them, and the
  warning mode then has to be good.
- **Names are forever.** Once people use a generated client, a changed naming
  rule breaks their code. The rules must be right before v0.1 is tagged, and
  each client records the names it was given.
- **jzon and CMUCL.** The failure is in loading (a floating-point trap). It may
  be easy to fix upstream; nobody has looked.
- **Generated code without tests against a real server.** The tests use answers
  from memory. Calling Azure needs an account, so whether a client works
  against the live service stays unverified until someone tries it.

## Alternatives considered

- **Read the specification at run time and generate nothing**, as Martian and
  tungsten-openapi do. Less code, but every program then parses a stranger's
  document each time it starts, and nothing can be reviewed, completed or
  browsed.
- **Convert Swagger 2.0 to 3.0 first.** One parser fewer. But 2.0 is the main
  input, conversion moves errors away from where they are in the file, and
  Azure's extensions belong to 2.0.
- **Start from TypeSpec**, Azure's source. It needs the TypeSpec compiler,
  which runs on Node, and serves Azure only.
- **A metaclass for schemas**, as json-mop has. Shorter classes, but it leans on
  the metaobject protocol, where implementations differ.

## Uncertainties

- The survey is of metadata; see its limits there.
- Everything about LispWorks above comes from documents, not from a run.
- The counts are of keywords in files. They say what appears, not what matters
  most to users.
- Whether the first-fit rule for `oneOf` is good enough isn't known until it is
  tried on specifications that lean on it.
- The timings were taken once, on a busy machine.
- That the seven layers hold is a design claim. Nothing of them exists yet
  except the small experiments named above.

[az]: https://github.com/Azure/azure-rest-api-specs/tree/d49130cc3e6fc86478d425a683e240bca35df2a5
[az-guide]: https://github.com/Azure/azure-rest-api-specs/blob/d49130cc3e6fc86478d425a683e240bca35df2a5/documentation/Getting%20started%20with%20OpenAPI%20specifications.md
[az-req]: https://github.com/Azure/azure-rest-api-specs/blob/d49130cc3e6fc86478d425a683e240bca35df2a5/documentation/validation/typespec-requirement.md
[oas]: https://spec.openapis.org/oas/
[oas32]: https://learn.openapis.org/upgrading/v3.1-to-v3.2.html
[clhs-cl]: https://www.lispworks.com/documentation/HyperSpec/Body/11_abab.htm
[llthw]: https://github.com/thephoeron/LLTHW/blob/469f87c/book/1-01-07-style-guide.md
