# Pitch: PROTOCOL-OMEGA — portable, idiomatic Common Lisp clients generated from published OpenAPI specifications, with the specification treated as untrusted data

Date: 2026-12-24, revised 2026-12-26 · Status: **proposed; waiting for Colin's approval. No library code yet.** Third version: shasht for JSON.
Author: Claude (Anthropic) · Orchestrator: "the Phoeron" Colin J.E. Lupton

This is the plan for the library in this repository, as a new implementation
from scratch. [SURVEY.md](SURVEY.md) has the prior art and
[BUILD-PLAN.md](BUILD-PLAN.md) the milestones and the decisions, D1 to D12.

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

The library itself follows Bishop's robust programming; see "Robust
programming".

## Premises checked

| Premise | Result | Source or reason |
| --- | --- | --- |
| Azure's published specifications are OpenAPI 3, so Swagger conversion can come second | **Disputed** | 16,478 of 16,510 files are Swagger 2.0, 26 are 3.0.0, two are 3.1.0 and four are 3.2.0. Azure's own guide says "Currently, we only support `OpenAPI Specification 2.0`" ([guide][az-guide]) |
| Azure's Swagger files are its source | **Disputed** | They are generated from TypeSpec, which [new API versions must use][az-req]. The Swagger files are still published, and are what this library reads |
| No Common Lisp library generates clients from OpenAPI | **Disputed** | At least five do; see [SURVEY.md](SURVEY.md) |
| A specification always says which host serves the API | **Disputed in part** | In Swagger 2.0, `host` is optional and stands for the server the document came from. In OpenAPI 3.0, `servers` may be missing, relative, or hold variables. 14,092 of Azure's 14,099 resource-manager files with operations name a host. Of its 928 data-plane files with operations, 799 leave the host to the caller and 35 name none. See "Pinned to the session's host" |
| The eight dependencies in the `.asd` load on the seven Lisps used in CI | **Disputed** | Serapeum, dexador and json-mop each fail on two or three. See "Dependencies" |
| The JSON reader in the `.asd`, yason, is safe for untrusted input | **Disputed** | It passes the characters of a number to `READ-FROM-STRING` (`parse.lisp`, line 57), so `[-e]` comes back as a symbol interned in the current package. Run on SBCL 2.6.11 |
| The library uri-template can render the paths of a specification | **Disputed** | It hands what is between the braces to the Lisp reader (`uri-template.lisp`, `READ-URI-TEMPLATE`), and its README allows any Lisp expression there. That is fine for code a person types, not for text from a stranger. It also implements draft 01, not RFC 6570 |
| simple-config returns a secret as it stands in the file | **Disputed** | It cuts a value at the first `#`, turns digits into an integer, a leading colon into a keyword, and `false` into `nil`. See "Credentials" |
| shasht can be given a stranger's JSON as it is | **Disputed** | `1e999999999`, read exactly, keeps it busy without end. It has limits for depth and for the length of a list, but none for strings, digits or the number of values. A key that is there twice shows only when objects are read as association lists. See "JSON" |
| shasht reads and writes numbers exactly | **Disputed** | Read as doubles, `0.3` becomes 0.30000000000000004 on all seven Lisps. Read as rationals, every number tried was exact on all seven. On ABCL, about a quarter of ordinary prices are written one digit off. See "JSON" |
| A request can be a function and an object that knows what it sends | **Verified** | As a subclass of `standard-generic-function`, on SBCL, CCL, ECL, ABCL, Clasp, CLISP and CMUCL. See "Requests as objects" |
| The definers' output is portable | **Verified for one example** | The example below compiled without warnings, loaded and ran against a stand-in for the runtime on SBCL, CCL, ECL, ABCL and Clasp |
| Hostile text can go through the Lisp printer and come back as the same data | **Verified in part** | 20 hostile strings, as docstring and as literal, read back equal with `*read-eval*` off on the seven Lisps. A small sample |
| Strict parsing won't reject real files | **Verified in part** | No duplicate keys in 16,527 files, read with shasht and with jzon to the same values, and no undefined field in any operation, parameter or schema of the 16,478 Swagger 2.0 files |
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
| `x-ms-long-running-operation` | 69,433 operations | Polling belongs in v0.1 |
| `x-ms-enum` open to new values | 118,913 of 140,490 | An unknown value must not be an error |
| `x-ms-discriminator-value` | 42,370 schemas | Subclass chosen by a field, with names from the extension |
| `x-nullable` | 39,261 | Null, false and absent must stay apart |
| Security definitions | 15,227 of 15,745 are OAuth 2 implicit | A token from the caller; no sign-in flow in v0.1 |
| Operation names of the form `Group_Verb` | 240,500 | Names follow the specification's own order |
| Two property names that become one Lisp name | 2 schemas | Collisions are real, and rare |
| Largest file | 731 operations; another has 1,199 definitions | Loading time matters |
| `x-ms-parameterized-host` | 851 files | The caller supplies the host |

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

1. **Text.** The bytes are decoded as UTF-8 by babel, strictly, up to a size
   limit.
2. **JSON.** A guard first counts over the text and refuses what passes a
   limit: depth, the length of a string, the number of values, the digits of a
   number, the size of an exponent. It builds nothing. Then shasht reads the
   text into strings, exact numbers, vectors, lists of keys and values, and
   three fixed markers for true, false and null. No symbol is made. A duplicate
   key is an error. *Promise: finite plain data.* See "JSON".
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
8. **Definers.** `defservice` and `defrequest` expand when the user compiles
   the file, so they are library code that runs on what came from a
   specification. They trust none of the layers before them, because people
   write these forms by hand as well. They check every part of the form
   against a fixed grammar, and evaluate no part of it. See "The definers".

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
- **Text for people** (titles, descriptions) goes into docstrings and the
  system's description only, as printed strings, and into one indented block of
  the README. Control characters, and the characters that reorder
  bidirectional text, are shown as their codes.
- **Text for the wire** (paths, JSON names) goes into string literals only,
  exactly. A line break or a control character there is an error.
- **Comments** hold no text from the specification at all.
- **Names of files, directories and systems** come from the caller only, never
  from the specification.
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
of the client's own package, and reading the file evaluates nothing. When the
user compiles the file, the definers either refuse a form or expand it to
operators that are in the library's own source. Generating never compiles or
loads the output; the caller does that.

**It doesn't guarantee** that the API is honest. A hostile specification can
still name a hostile server, describe an operation as something it isn't, or
ask for data it shouldn't have. It also doesn't cover faults in the Lisp, in
the JSON reader or in the HTTP client. Tests can corroborate the guarantee and
could falsify it; they can't prove it. BUILD-PLAN.md lists them under F3.4
and F4.4.

### Pinned to the session's host (D6)

**Every request of a session goes to the session's own host**: the scheme,
host and port of its base address. This is always on. A request to anywhere
else is refused before a connection is opened, with a condition that names the
address and who asked for it: a redirect, the link to a next page, the address
of a long-running operation, or a server that the specification names for one
path or operation.

- **Only the user can widen it**, by naming more hosts on the session. Nothing
  in a specification, a generated file or an answer from a server can.
- **Credentials go to the session's host alone.** A host that the user adds
  gets requests without them, unless the user says otherwise for that host.
- **The host from the specification is a starting value, not a proof.** The
  user can read it from the session, and give another when making one. In
  Azure's own files, 25 name the address `169.254.169.254`, which is only
  reached from inside a machine of its own cloud, and ten name
  `localhost:19080`.
- **When the specification gives no complete address**, a session can't be made
  without one: the error says what to supply. The library never guesses the
  place the document came from, though both standards would allow it, because
  it reads files and doesn't know.
- **When the host has gaps for the caller to fill** (`x-ms-parameterized-host`
  in Azure, server variables in OpenAPI 3.0), the base address is a URI
  template. The session is given values for its variables, or the whole
  address. It is expanded once, when the session is made, and the result is
  what the session is pinned to.
- **When operations name several servers**, as OpenAPI 3.0 allows for each path
  and operation, the session still has one host. Operations of another server
  are refused until the user adds that host, and the generator's report lists
  which operations those are and what they need. With several servers for the
  whole API, the first is the starting value.
- **HTTPS only**, unless the user sets a base address with HTTP.

It covers the requests made through a session, not the rest of the Lisp image.
It compares names of hosts, not their network addresses, so it relies on TLS to
show that a host is the one it names.

The host has to be the caller's more often than not in part of Azure: 851
Swagger files use `x-ms-parameterized-host`, among them 799 of the 928
data-plane files that have operations. None of the variables was found marked
as belonging to a single operation. So this extension is in v0.1; without it,
those services couldn't be used at all.

### A specification can't redefine the library

A hostile specification may name an operation `defrequest`, or a schema
`Session`. Neither can replace anything of the library, or of Common Lisp:

- **Names become symbols of the client's own package only**, and that package
  uses `cl` and nothing else. So the name `defrequest` becomes
  `bookshop::defrequest`, another symbol than `protocol-omega:defrequest`, and
  the file always writes the library's own with its prefix. A name that would
  be one of `cl` gets a suffix.
- **No text is ever a form.** A definition needs an operator, and every operator
  comes from the generator's own code.
- **The generated `defmethod` forms** add to one function of the library,
  `schema-properties`, and only for the client's own classes.
- **The caller names the package**, and the generator refuses the name of a
  package that the library or its dependencies use.

People also write clients by hand, perhaps in a package that uses
`protocol-omega`, where `defrequest` *is* the library's symbol. So the definers
have a check of their own, when they expand and again when the code is loaded:

- a name whose home is the library's packages or `common-lisp` is refused, for
  a service, a request and a parameter;
- a request may take only a name that is new or already a request, and a
  service only one that is new or already a service. So neither can replace any
  other function, macro or class, whoever it belongs to.

In a trial, a client whose operations were called `defrequest`, `defservice`,
`call-request`, `transmit` and `find-request`, with a schema `session`, was
compiled, loaded and called on SBCL, CCL, ECL, ABCL and Clasp. Every function,
macro, class, variable and method of the library was the same afterwards, and
twelve forms that tried it by hand were all refused. The comparison did notice
a function that was redefined on purpose. Methods were compared by what they
specialize on.

**What this can't stop** is other code. Common Lisp lets any code in the same
image redefine the library's functions and macros. The guarantee is about what
a specification can do, not about other programs that the user loads.

Answers from a server are untrusted data too. They go through the same JSON
layer with its limits, and never intern a symbol.

## Robust programming

**Decided:** this repository follows Bishop's four principles of robust
programming ([Bishop][bishop], section 2) strictly, and shows it with
cl-falsify, whose README names the same four. The trust boundary is the first
of them, applied to specifications. Here all four apply to the whole library,
each as rules that a test could falsify:

| Principle, in Bishop's words | What it means here | What could falsify it |
| --- | --- | --- |
| **Paranoia.** "If your program or library doesn't generate it, don't trust it." | Specifications, answers, credentials files and manifests are checked before use. So is what other libraries return: the kind of each value from shasht, the status, headers and body from Dexador, the text from simple-config, the string from a credential function. Waiting goes by the running time of the Lisp and by a count of questions, not by the clock on the wall, which can be set back | Drawn input at each entry, and stand-ins for shasht, Dexador and the clock that lie |
| **Stupidity.** "Assume the user or caller won't understand your interface, and will send anything through it." | Every exported operator, both definers included, checks its arguments and signals `invalid-argument` or `invalid-definition`, with the operator, the argument, the value and what was expected. A `use-value` restart where another value makes sense. A credential is never shown as the value | Drawn wrong arguments for every export: any other condition, or none, falsifies the claim |
| **Dangerous implements.** "If any data structure is visible to the user or caller, assume it will change between references." | See the next table | Take what a reader returned, change it, read again, send again |
| **Can't happen.** "If you are sure it can't happen, check for it and return or print an error." | The library's own invariants are checked in every build, whatever the optimization settings, and signal `internal-error`, which asks for a bug report. Examples: a dispatcher with no entry for a kind, a file that reads back differently, an address at the very point of sending that isn't the one that was checked | Faults put into a copy of the library on purpose, each of which has to end in that condition |

Requests that can be inspected, and schema objects with accessors, pull against
the third principle. So each object belongs to one side:

| Object | Belongs to | What the other side gets |
| --- | --- | --- |
| Requests, services, templates, sessions, HTTP requests, responses, operations, reports | The library | Readers only, and no exported way to set a slot. A reader that returns a list, string or table returns a fresh copy. To change a session's host or credentials, make another session, so the pin can't move while a request is under way |
| Schema objects, and lists and tables inside them | The caller, who may change them at any time | The library reads each slot once, checks it, and turns the whole body into text before it checks the host and sends. A change after that has no effect on what is sent |
| Decoded answers | The caller, from the moment they are returned | The library keeps no reference to them |
| Lists and strings that the caller passes in | The caller | Copied when the object is made |

The address that is checked and the address that is sent are the same string,
taken once.

**Limits, stated plainly.** Common Lisp has no private slots: `slot-value` and
a double colon reach everything, and methods on `call-request` or `transmit`
can do as they like, since that is what they are for. The rules hold for the
exported interface. cl-falsify has no tool of its own for dangerous implements
yet, so those tests are written by hand after the pattern in its README. And a
passed test corroborates a rule; it doesn't prove it.

The README says which discipline this is and claims, for each principle, only
what the tests show at that point. It starts in M1 and grows with each
milestone.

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

The library to be generated from it. It was written by hand for this pitch.
With a stand-in for the runtime, ASDF compiled and loaded it without a warning,
and a call built the right address, on SBCL, CCL, ECL, ABCL and Clasp:

```text
bookshop/
  bookshop.asd
  README.md          (not shown)
  src/package.lisp
  src/service.lisp
  src/schemas.lisp
  src/requests.lisp
```

```lisp
;;;; bookshop.asd

;;;; Generated by protocol-omega 0.1.0 from a Swagger 2.0 document.
;;;; Generate this library again instead of editing it.

(defsystem "bookshop"
  :description "Bookshop, version 2026-01-01."
  :version "0.1.0"
  :depends-on ("protocol-omega")
  :pathname "src/"
  :serial t
  :components ((:file "package")
               (:file "service")
               (:file "schemas")
               (:file "requests")))
```

The other files start with the same comment, left out here.

```lisp
;;;; package.lisp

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
```

```lisp
;;;; service.lisp

(in-package #:bookshop)

(protocol-omega:defservice bookshop-service
  :documentation "Bookshop, version 2026-01-01."
  :base-uri "https://api.bookshop.example/v1"
  :security ((:api-key :header "X-Api-Key")))
```

```lisp
;;;; schemas.lisp

(in-package #:bookshop)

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
```

```lisp
;;;; requests.lisp

(in-package #:bookshop)

(protocol-omega:defrequest bookshop-service books-get (:get "/books/{isbn}")
  (:documentation "Get one book.")
  (:parameters
   (isbn :in :path :type :string)
   (include-reviews :in :query :name "includeReviews" :type :boolean))
  (:responses
   (200 'book)
   (:default 'problem :error)))
```

Used like this, once the runtime exists:

```lisp
(defparameter *shop*
  (make-instance 'protocol-omega:session
                 :service (make-instance 'bookshop:bookshop-service)
                 :credentials (protocol-omega:config-credential
                               (uiop:xdg-config-home "bookshop/credentials")
                               :api-key))
  "A session that talks to the bookshop and to no other host.")

(bookshop:book-title (bookshop:books-get *shop* "9780262510875"))

;; The request is also an object.
(protocol-omega:request-path #'bookshop:books-get)
(mapcar (lambda (isbn) (bookshop:books-get *shop* isbn)) *wish-list*)
```

### Requests as objects

**Decided (D1): requests and services have definers, `defrequest` and
`defservice`**, in generated files and in clients written by hand. Colin asked
for them, for two reasons. A request should be a first-class object that can be
called, which `defmethod` alone doesn't give. And all the machinery of requests
should be in one file, so that no client repeats calls to other libraries.

**A request is a generic function that also knows what it sends.** Its class,
`request-object`, is a subclass of `standard-generic-function` with slots for
its service, method, path, parameters and responses. `(defrequest ...)`
expands to three things:

1. a `defgeneric` with the standard option
   [`:generic-function-class`][clhs-dg], so that the function made is a
   `request-object`, with a lambda list and a docstring written from the
   checked description;
2. one method on `session`, which hands the arguments to one generic function,
   `call-request`;
3. a call that stores the checked description in the object.

What a user can do with it:

| | How |
| --- | --- |
| Call it, pass it, map it | It is a function: `books-get`, `#'books-get`, `funcall`, `mapcar` |
| Inspect it | `request-service`, `request-http-method`, `request-path`, `request-parameters`, `request-responses` |
| Wrap one request | An `:around` method on it, with `&allow-other-keys` in its lambda list |
| Wrap every request, or every one of a service | An `:around` method on `call-request`, by the class of the request, session or service |
| Change what one kind of session does | A subclass of `session`, and methods on it |
| Define it again | The object stays the same one, so whoever holds it sees the new definition. If the required arguments changed, the user's own methods on it must go first, as for any generic function |
| See its arguments and documentation in an editor | It has the lambda list and docstring of an ordinary generic function |

**Tried first: a plain funcallable object.** The obvious design is an instance
of a class whose metaclass is `funcallable-standard-class`, stored as the
function of its name. Both were built as throwaway experiments and run on the
seven Lisps:

| | Plain funcallable object | Subclass of `standard-generic-function` |
| --- | --- | --- |
| `functionp`, `typep`, calls, `mapcar`, inspection, loading from a fasl | Worked, except that the first calls failed on CMUCL | Worked on all seven |
| Argument list for an editor | Lost or wrong on CCL, ECL, ABCL, CLISP and Clasp | Kept on all seven through closer-mop. ABCL's own `arglist` function doesn't show it |
| Compiler's check of calls | CCL warned that correct calls pass too many arguments | No false warning |
| `documentation` of the name | Failed on ECL, `nil` on CLISP | Worked on all seven |
| The user's own methods on one request | No | Yes |

So the second is proposed. It meets the same wish, and everything that works on
generic functions works on requests.

Two limits were found. `trace` replaces the function of a name on some Lisps
(ECL, ABCL, Clasp and CLISP here), so while a request is traced
`#'books-get` is the tracer and not the request. The library therefore finds a
request by its name, with `find-request`, and tracing doesn't break calls. And
the metaobject protocol differs between Lisps, so the class adds slots and
nothing else: it specializes none of the protocol's own functions.

### The definers

The forms follow the README's sketch. `defservice` takes properties in the
style of a system definition and expands to a `defclass`. `defrequest` takes
the service, the name, the method with the path, and clauses.

**Nothing in either form is evaluated.** The grammar is fixed: a class is
written `'book` as in the README, and only a quoted symbol is accepted there.
The expander refuses, with an `invalid-definition` that names the form and the
fault:

- a name or parameter that is `nil`, a constant, a keyword, a lambda list
  keyword, or a symbol of `common-lisp` or of the library, or two parameters of
  one name;
- a name that is already taken by something else than a request or a service;
- a clause, option, method, type or status that isn't in the fixed lists, or
  that appears twice;
- anything but a string where text belongs, and a path with a control
  character or without a leading `/`;
- a path whose variables aren't exactly the path parameters.

What it passes on is therefore of two kinds: symbols it has checked, as names
of the function and its parameters, and data it has checked, inside `quote`.
A trial version refused 32 hostile forms of 32 on SBCL, CCL, ECL, ABCL and
Clasp, among them Lisp calls in every place a value can stand. Those were
written by hand, so they are examples and not evidence of completeness; F3.4
plans the real test.

**One file.** `src/requests.lisp` holds the class, both definers,
`call-request` and the only call to Dexador. The same rule holds for the other
libraries: shasht, babel, cl-base64, quri and simple-config are each called from
one file.
A test reads the sources and fails if another file names them.

### URI templates as functions

A path such as `/books/{isbn}` is a URI template. The library reads one as
data and returns a function of its variables:

```lisp
(defparameter *book-uri* (protocol-omega:parse-uri-template "/books/{isbn}{?q}")
  "Where a book is.")

(funcall *book-uri* :isbn "a/b c")      ; => "/books/a%2Fb%20c"
(funcall *book-uri* :isbn "1" :q "é&")  ; => "/books/1?q=%C3%A9%26"
(funcall *book-uri* :isnb "1")          ; error: not a variable of the template
```

- It is an object of the class `uri-template`, funcallable on the same basis as
  a request. Its string and its variables can be read from it, and it can be
  given a name with `(setf (fdefinition 'book-uri) ...)`.
- **The string is only ever data.** Parsing makes strings and a few fixed
  marks. No symbol is made: a keyword in a call is compared with the names in
  the template by its letters, and a string can be used for a name that differs
  only in case from another.
- **Arguments are checked**: an unknown name is an error, and so is a value
  that can't be written as text. A request also refuses a missing path
  parameter, which a bare template, by RFC 6570, leaves out.
- **Encoding depends on the place**, as [RFC 6570][rfc6570] says for each of its
  operators. The percent-encoding itself comes from quri, which Dexador already
  depends on.
- **All four levels of the RFC**, because OpenAPI 3.0 defines its `simple`,
  `label`, `matrix` and `form` styles by them. Paths in Swagger 2.0 need only
  the first level, and a path in a specification may use nothing more.

A trial version of under 200 lines gave the expected result for all 206 cases
of the RFC's [public examples][ut-test] on SBCL, CCL, ECL and Clasp. On ABCL
one differed: cutting `𝄞` to one character fails there, because ABCL's
characters have 16 bits.

This replaces the library uri-template, which can't be used for a
specification's text without breaking the trust boundary (see "Premises
checked"). No implementation of RFC 6570 was found by name in the 2026-11-29
Quicklisp dist, or by a web search. [cl-uri-templates][cut], outside the dist,
follows the older draft and interns the names.

### JSON

**Decided (D2): shasht reads and writes the JSON**, and nothing here writes its
own encoder for JSON, UTF-8 or base64: babel does the second and cl-base64 the
third. shasht hands no text to the Lisp reader and makes no symbol from it, as
far as its source shows, and it loads on all seven Lisps. In a trial on SBCL it
read all 16,527 of Azure's files to the same values as jzon, a second reader,
in under twice the time with the guard included.

It wasn't made for hostile text or for exact numbers, so it is called with
care, from one file, `src/json.lisp`:

**Before reading: the guard.** One pass over the text counts depth, values, the
length of each string and the digits and exponent of each number, and stops at
the first that is too large. It also refuses an escape that is half of a
surrogate pair, which some Lisps read as a wrong character, and any character
outside a string that isn't ASCII, because some Lisps take the digits of other
scripts for digits. It is no parser: it makes no value and doesn't judge whether the text
is JSON. Up to the first fault in a text, it and shasht agree on what is inside
a string, so a number that shasht reads has been counted. shasht's own limit on
depth stays on as a second check.

**Reading.**

- Numbers are read exactly, as integers and rationals: `0.3` is 3/10. This is
  asked for with `:float-format 'rational`, a value that works because of how
  shasht computes and isn't in its documentation, so a test on every Lisp has
  to watch it. The sign of `-0.0` is lost.
- A property of type `number` becomes the double nearest to the exact value. The
  library computes it with integers, because `coerce` isn't exact everywhere:
  for numbers with many digits it was wrong in 65 of 5,000 cases on CCL and 915
  on ABCL, and never on SBCL, ECL and Clasp. The computed value was
  right in all of 15,000 cases on each of the five. A number beyond the range of
  doubles is an error.
- Objects are read as association lists, so that both of two equal keys arrive
  and can be refused. An empty object is then `nil`, so false is read as a
  marker of its own, and becomes `nil` only when an object is decoded (D4).
- shasht's errors carry no place in the text, and some can't even be printed. The
  library signals its own, with the position at which reading stopped.

With the guard in front, a trial on SBCL, CCL and ECL refused all 188 texts of
the public [JSON parsing test suite][jts] that must be refused, and accepted 93
of the 95 that must be accepted. The other two have a key twice, which is refused
on purpose. ABCL refused nine more, all with characters it doesn't have.

**Writing.** What shasht writes is read back, exactly, and compared before it is
sent. If it isn't the same, the call signals an error instead of sending
something else. This is needed today, as the trial shows. A number counts as
written wrong when its text stands for another double:

| | SBCL | CCL | ECL | ABCL | Clasp |
| --- | --- | --- | --- | --- | --- |
| Prices written wrong, of 5,000 with two decimals | 0 | 0 | 0 | 1,222 | 0 |
| Numbers written wrong, of 5,000 with up to 17 digits | 0 | 0 | 0 | 2,226 | 0 |
| Characters above U+FFFF | Right | The rare ones wrong, such as the tags in some flags | Right | See below | Most wrong, but emoji right |

- The wrong numbers come from ABCL's own `(format nil "~E" 57580.67d0)`, which
  gives 5.7580670000000005d+4. shasht prints numbers with it.
- The wrong characters are those that a Lisp calls not graphic. shasht writes
  them as an escape with five digits, where JSON has two escapes with four.
- **ABCL has no characters above U+FFFF.** Both babel and shasht turn one into
  another character there without a word, `😀` into U+F600. So on ABCL such
  text is refused, coming in and going out. None of Azure's files has one.

**The cure is upstream** (D12): shasht could print floats as the Lisp prints
them, which was right in every case on all five, and write those characters as
pairs. Both look small. Until then, a client on ABCL can't send about a quarter
of ordinary decimals as doubles, and says so instead of sending them wrong.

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
- **Null and absent** (D4, proposed): an absent property is an unbound slot,
  JSON null is `:null`, false is `nil`. A keyword argument is sent only when it
  is supplied, so `:include-reviews nil` sends `false`.

### Requests and responses

- The arguments of a request are the session, then the required parameters,
  then the rest as keywords.
- An operation returns **two values** (D3, proposed): the decoded body, and a
  `response-object`; see "What was sent, and what came back". This answers the
  question the README leaves open: the wrapper is there for those who want it
  and out of the way of those who don't.
- The status picks the class, exact status first, then a range such as `4XX`,
  then `default`. Success returns; anything else signals a `service-error`
  that holds the decoded error and the response. The choice is made in a
  generic function with the status as an argument, so a user can add a method
  for `(eql 404)`.
- A request belongs to a service, and a session of another service refuses it.
- **Paging:** a function calls another on each page or each item, following
  `x-ms-pageable`.
- **HTTP** goes through one generic function, `transmit`, on a transport
  object. Its method for the default transport is the library's only call to
  Dexador. The generic function earns its place twice: tests answer from memory
  through it, and the check of the host stands in front of it. Redirects are
  followed by the library, not by Dexador, so that each hop is checked. The
  library contains no HTTP client of its own and won't get one.

### What was sent, and what came back

**Decided:** the final HTTP request and response can be inspected in full.
Three classes, so that no name means two things:

| Class | What it is |
| --- | --- |
| `request-object` | The definition: what `defrequest` makes, before any arguments |
| `http-request` | One message as sent: the method, the final address, the headers and the body, after templates, defaults and credentials |
| `response-object` | One answer: the status, the headers, the raw body, the decoded body, and the `http-request` it answers |

- **Where to find them.** The second value of a call is the `response-object`,
  and `response-request` gives its `http-request`. A `service-error` and an
  `operation` lead to theirs the same way. After redirects,
  `response-history` gives the earlier answers in order, each with the request
  of its own hop. An operation keeps the first exchange and the latest one, not
  every question it asked.
- **They are snapshots.** Readers give everything, as fresh copies, and nothing
  can be set.
- **Credentials** (D11, proposed). Printing an `http-request` shows the method, the size of the
  body and the address, without its credentials. In what
  `http-request-headers` and `http-request-uri` return, the text
  `[credential]` stands in the place of each one, so that a value pasted into a
  log or a bug report is harmless. `(http-request-headers request :credentials
  t)` returns exactly what was sent, and so does the same argument for the
  address, since an API key can stand there. The user has to ask for it by
  name, each time. The library marks what it put in as a credential itself; it
  can't know that a value in the user's own parameters or body is secret.
  Printing a response shows only its status and size, because its headers can
  hold tokens.
- **Complete, as far as we can see.** Dexador adds some headers when they are
  missing, such as `User-Agent`, `Accept` and `Connection`. The library sets
  each of these itself, so they are in the snapshot. On Windows, Dexador hands
  the message to WinHTTP, which may add more that nobody here can see.
- **Without sending.** `(prepare-request #'bookshop:books-get *shop* "978")`
  returns the `http-request` that a call would send, and opens no connection.
  It costs little, because `transmit` receives the same object, and it is worth
  having: tests can compare it, and a person can look before a request that
  changes something. The user's own methods run as in a real call, up to the
  point of sending.

### Long-running operations

Some operations answer before the work is done, and the client asks again until
it is. Azure marks them `x-ms-long-running-operation`. They are in v0.1 (D7).
Measured in the Swagger files, on the 68,897 operations marked `true`:

| What | Count | What it asks of the design |
| --- | --- | --- |
| Method | 22,630 POST, 19,888 PUT, 18,792 DELETE, 7,520 PATCH, 67 GET | The rules can't depend on PUT alone |
| `final-state-via` given | 44,329: `location` 29,598, `azure-async-operation` 13,648, `original-uri` 1,008, `operation-location` 75 | Four ways to get the final result |
| Neither that option nor a polling header declared | 20,071 | Go by what the server sends, not by what the file declares |
| `azure-async-operation` chosen, but that header not declared | 7,316 of 13,648 | The same |
| `Retry-After` declared | 23,573 | A default interval is needed |
| `final-state-schema` | 8,797 | The type of the result, when given |

**What a call returns** (D10, proposed): an `operation` object, and the
response. The work may take an hour, so waiting is a step of its own:

```lisp
(let ((operation (disks:disks-create *azure* "group" "disk" disk)))
  (protocol-omega:operation-status operation) ; => :running
  (protocol-omega:wait operation :timeout 600)) ; => the disk, and the response
```

**The rules**, from Microsoft's documentation of
[asynchronous operations][az-lro], AutoRest's [description of the
option][autorest-lro] and the behaviour of its [Python client][az-poll], read
for its behaviour only:

1. *Where to ask.* The first of these that the first answer offers: the address
   in `Operation-Location` or `Azure-AsyncOperation`; the address in
   `Location`; for PUT and PATCH, the resource itself, when its body has a
   `provisioningState` that isn't final or the status is 201 or 202. With none
   of them the operation is already done.
2. *When it is done.* At a status address, the body's `status`; at the
   resource, `properties.provisioningState`. `Succeeded`, `Failed` and
   `Canceled` are final, in any letter case and with either spelling of the
   last. Every other value means that it still runs. At `Location`, 202 means
   that it still runs, and another success that it is done. A new `Location` in
   an answer replaces the old one.
3. *Where the result is.* With `location`, a last GET of the first answer's
   `Location`. With `azure-async-operation` or `operation-location` on POST,
   the last status answer. Otherwise the body's `resourceLocation` if there is
   one, the resource itself for PUT and PATCH, `Location` for POST, and else
   the last answer. The result has the type of `final-state-schema`, or that of
   the operation's success response.
4. *How long between questions.* `Retry-After`, in seconds or as a date, kept
   between a least and a most that the user can set, so that a server can
   neither make the client spin nor sleep for a year. Without it, 30 seconds,
   as in Microsoft's Python and [Rust][az-rust] clients.
5. *When to give up.* A time limit and a limit on the number of questions, both
   with a finite default. Reaching one signals `operation-timeout`, which holds
   the operation, so the user can wait again later.
6. *Failure.* `Failed` and `Canceled` signal `operation-failed` and
   `operation-canceled`, with the server's error.
7. *Every address* above is pinned like any other request.

The two sources disagree in one place. AutoRest's text says that
`final-state-via` applies to POST only, yet 29,198 of the 44,329 operations
that set it use another method. The Python client follows `location` for every
method and the two status values for POST only, and rule 3 does the same.

**Cancelling** means two things. *Stopping the wait*: `stop-waiting`, from
another thread or from a handler, ends it at the next question; the server goes
on. *Stopping the work*: the files give no general way to ask for it. 1,123
operation names in them contain "cancel", and those are requests like any
other.

Nothing here is Azure's alone except the names of the extension and one
header. A clause of `defrequest`, `(:long-running :final-state-via :location)`,
holds the option, so it can be written by hand for other APIs.

### Credentials

- A credential is a string or a function that returns one, set on the session.
  A session never prints it. API keys, basic and bearer authentication are in
  v0.1; OAuth 2 sign-in flows are not.
- **From a file:** `config-credential` takes a path and a key and returns such a
  function. It reads the file with simple-config, with `:parse-lists nil` and
  `:set-internal-var nil`, so that commas don't split a secret and no global
  variable keeps it. The file is read when a credential is needed, so a changed
  secret is seen.
- **A secret is never silently changed.** simple-config parses values, and has
  no option to stop that. In a trial of its 2023-06-18 release, `ab#cd` came
  back as `"ab"`, `000123` as the integer 123, `:abc` as a keyword, and `FALSE`
  and an empty value as `nil`. Base64 with `/`, `+` and `=` came back whole. So
  `config-credential` compares the result with the text of that line, and if
  they differ it signals an error that names the file, the key and the reason,
  and never the value. Such a secret can't be kept in the file until
  simple-config can return the text as it is. The right cure is a small option
  there; offering it to its author is for Colin to approve.
- **Where the file is** is the caller's choice. UIOP's `xdg-config-home` gives
  the usual place: `~/.config/` on Linux, and `config\` below the user's local
  application data on Windows. A leading dot hides a file on Linux but not on
  Windows.
- **Who can read the file:** neither the standard nor UIOP can tell, so v0.1
  doesn't check. The documentation says how to restrict it on each system.
- The library never writes such a file.

### Whole libraries, not only files

The generator writes a source library that is ready to load: a system
definition, a package, the service, the schema classes, the requests and a
README. It is written in protocol-omega's own interface, `defservice` and
`defrequest` included, so a generated client and one written by hand look the
same, and a person can read, compare and commit it.

- The README lists the requests and classes, says how to load the library and
  make a session, and names the file it came from. It uses the checked Lisp
  names. Text from the specification stands only in an indented block, with
  control characters shown as codes, so it can't become a link or HTML there.
- The caller gives what a specification can't: the name of the system, its
  license and author, and its version. The API's own version, such as
  `2026-01-01`, goes into the description, because it isn't one that ASDF
  accepts.
- A second function returns the forms without writing files, for exploring at
  the REPL.
- Generating while a system loads is left out of v0.1: it would make every
  build of a user's program depend on the specification and the generator, and
  nobody would have read the code that runs.

### Many libraries at once

A batch tool takes many specifications and writes one library for each service
and API version. It is a function at the REPL, and a small script in Common
Lisp calls the same function from the command line. It is in v0.1.

- **What goes in:** a directory; a list; or a manifest, a JSON file that names
  each library, its specification files and its options, read by the same safe
  reader. A predicate or a list chooses services and versions, for example the
  latest stable version of each. In Azure's repository, the version is a
  directory: 4,265 directories below `stable` or `preview`, 2,134 of them
  stable, with up to 150 files in one.
- **One failure doesn't stop the rest.** A library is written to a temporary
  directory and moved into place only when all of it is finished and read back.
  If it fails, whatever was there before stays, the report has the located
  error, and the run goes on. The script exits with an error status if any
  failed.
- **The same input gives the same output**, byte for byte, in any order and on
  every Lisp: no dates, no paths of the machine, nothing that depends on the
  order of a hash table.
- **Running again** changes only the files whose content differs, so ASDF
  doesn't compile the rest again. A file that this library didn't write is
  never replaced or removed. A file it wrote and no longer needs is reported,
  and removed only when the caller asks. Changes made by hand to a generated
  file are lost, as its first lines say; version control shows them.
- **The report**, as text and as JSON: each library with written, unchanged or
  failed; the operations and features left out, with the place in the file and
  the reason; and totals by reason.
- **Memory:** one library at a time, and nothing is kept from one to the next
  but its line in the report.
- **In parallel:** by several processes, each taking every *n*th library
  (`:shard 0 :of 4`), and not by threads, which differ between Lisps. A
  throwaway script that worked this way read all 16,527 files and counted
  what they say about hosts in 8 seconds, with four SBCL processes on four
  cores. Generating will take longer; how much is measured in M5.

### Large specifications

- The caller chooses by tag, by operation name or by path. Schemas that no
  chosen operation reaches are left out.
- One system for each service and API version. Each is complete by itself in
  v0.1, so two services each get their own copy of a shared type.
- A rough measurement of a synthetic client the size of Azure's largest counts
  (731 `defrequest` forms, 1,199 classes) with the trial definers, all four
  Lisps at once on four cores:

| | Compile | Load |
| --- | --- | --- |
| SBCL 2.6.11 | 6.7 s | 1.2 s |
| CCL 1.14 | 9.5 s | 2.2 s |
| ECL 21.2.1 | 84.9 s | 8.5 s |
| ABCL 1.9.2 | Not finished within the 170 s allowed | |

ECL compiles through a C compiler. For ABCL, the choice above has to keep
clients to the part in use.

## What portable means here

A generated file must:

1. compile with neither warnings nor style warnings, and load, on every Lisp in
   CI that the runtime supports;
2. use only `cl` and exported symbols of `protocol-omega`: no `#+`, no `#.`, no
   double colons;
3. need only the runtime and what it depends on. The generator and the
   specification are not dependencies of a client;
4. come out byte for byte the same on every Lisp in CI. The standard leaves the
   layout of the pretty printer to each implementation, so the library lays
   out its few kinds of form itself.

## What idiomatic means here

A person who opens a generated file should find:

1. only `defsystem`, `defpackage`, `in-package`, `defservice`, `defclass`,
   `defmethod` and `defrequest` at top level, and `defmethod` only for
   `schema-properties`;
2. a docstring on every definition and every slot, as LLTHW's
   [style guide][llthw] asks, and its layout: lower case, hyphens, no tabs, one
   blank line between definitions, closing parentheses together;
3. no symbol that needs vertical bars, and none that hides one of `cl`;
4. inheritance where the specification has it, rather than repeated slots;
5. ordinary calls: required arguments by position, optional ones by keyword,
   multiple values, conditions for errors.

Each of these is a test in the build plan, except that whether a file reads
well needs a person. M5 ends with Colin reading one.

## Portability

Tested on 2026-12-24 by loading each system through Quicklisp (dist
2026-11-29) in a fresh process on x86-64 Linux: SBCL 2.6.11, CCL 1.14, ECL
21.2.1, ABCL 1.9.2, Clasp 3.0.1 (nightly), CLISP 2.49.93+ and CMUCL 21f. These
are the versions hyperlattices' CI installs. "Loads" means only that.

**The library will run on SBCL, CCL, ECL and ABCL**, because Dexador is
required and loads on no other of the seven. Each failure was traced by loading
Dexador's dependencies one at a time:

| Lisp | What fails | Can it be fixed? |
| --- | --- | --- |
| Clasp | cffi. Since [a change of 2026-08-20][cffi-clasp] it uses `clasp-ffi:%foreign-funcall-varargs`, which its author says "does not exist in released Clasp". It wasn't found in Clasp's main branch today either. That stops cl+ssl and static-vectors, and so Dexador | Yes, and not here: by a Clasp that has the function. With SSL left out, as a test only, Dexador loaded. Clasp's job can then come back without a change to this library |
| CLISP | Two causes. bordeaux-threads refuses a CLISP built without threads, as Ubuntu's is. And fast-io defines a method on `output-stream-p`, which isn't a generic function there | Only by a CLISP built with threads and a change to fast-io. static-vectors, too, has no support for CLISP |
| CMUCL | bordeaux-threads 0.9.4 has no `atomic-cas` for it | Only by a change in bordeaux-threads. Its loss is accepted |

The generator and the parsers use nothing of these, and the experiments with
requests and definers ran on Clasp too. By the project's standards, a Lisp that
fails because of a dependency gets no CI job, and the README says why.

### Dependencies

| System | What it is for | Loads on | LispWorks 8.1, Windows | Decision |
| --- | --- | --- | --- | --- |
| closer-mop | The class of requests and of templates | All seven | Its README lists 8.1.1 | Keep |
| alexandria | Small utilities | All seven | Not stated | Keep |
| dexador | HTTP | SBCL, CCL, ECL, ABCL | Not stated. On Windows it uses WinHTTP instead of OpenSSL | **Required (decided)** |
| *shasht* (new) | JSON | All seven | Not stated | **Replaces yason (decided)**. See "JSON" |
| *babel* (new, but Dexador brings it) | UTF-8 | All seven | Its source has a case for LispWorks | Add |
| *cl-base64* (new, but Dexador brings it) | Base64, for basic authentication | All seven | Not stated | Add |
| yason | JSON | All seven | Not stated | **Goes (decided)**: it hands text to the Lisp reader |
| simple-config | Settings and credentials in files | All seven | Not stated | **Stays (decided)**. See "Credentials" |
| *quri* (new, but Dexador brings it) | Percent-encoding, and taking addresses apart | All seven | Not stated | Add |
| uri-template | URI templates | All seven | Not stated | Proposed: replaced by the library's own template object. The wish for templates as functions stays; the reason against the library is that it hands placeholders to the Lisp reader |
| serapeum | Small utilities | SBCL, CCL, ECL, ABCL | Its README names LispWorks | Proposed: leave out until something needs it. It would cost no Lisp that Dexador doesn't cost already |
| json-mop | CLOS objects to JSON and back | All but CLISP and CMUCL | Not stated | Proposed: drop. Its README says that a JSON null becomes an unbound slot, so null and absent can't be told apart, and that unknown keys are skipped. Azure marks 39,261 places as nullable |

**LispWorks 8.1 for Windows** was not tested at all. What may differ there:

- *Requests.* Its manual documents funcallable instances and
  `validate-superclass`. closer-mop puts its own `funcallable-standard-class`
  and `standard-generic-function` in the place of the built-in ones there. The
  library takes the metaclass from closer-mop and the superclass from `cl`, and
  that mixture has to be tried. In the same way, `defgeneric` and `defmethod`
  must be those of `cl`.
- WinHTTP through CFFI in Dexador; line endings and the default external
  format when files are written and read; the length of paths, since Azure's
  are long.
- shasht, which says nothing about LispWorks: whether it accepts
  `:float-format 'rational` there, and how LispWorks prints doubles with `~E`
  and which characters it calls graphic.
- Image delivery, which removes what it thinks is unused. A request finds
  itself by its name, and a response finds its class by its name, so both have
  to be kept.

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

## What to test against

- **Written by hand for this library:** the Bookshop in Swagger 2.0 and in
  OpenAPI 3.0, extended to cover paging, long-running operations, nullable
  fields, discriminators, maps and a host with variables. Its expected output
  is written by hand from the specification, not by the generator. Output that
  the generator made can only show that something changed, not that it is right.
- **The OpenAPI Initiative's [examples][oas-ex]:** eight specifications in 2.0,
  one of them split over several files, and six in 3.0. Copies need a credit,
  since the collection is under CC BY 4.0. `petstore-expanded` is nearly the
  same API in both versions: the operations agree, and the schemas differ only
  in where `"type": "object"` is left out. The plain `petstore` differs more: in
  3.0, `POST /pets` has a body, and in 2.0 it has none. None of them has paging,
  long-running operations or nullable fields.
- **One of Azure's files**, for those three together:
  `Microsoft.Orbital/preview/2024-01-31-preview/planetarycomputer.json`, 18 kB
  with six operations, and the two shared files it refers to. Azure's
  repository is under the MIT License.
- **All of Azure's files**, by the batch tool, by hand and not in CI.
- **Live, by hand only and never in CI:** the public pet store servers.
  [One][ps2] serves a 2.0 document with a host and 20 operations. [The
  other][ps3] serves a 3.0.4 document with 19 and only a relative server,
  `/api/v3`, so the caller has to supply the host. Read calls come first, and
  nothing is asserted about data that anyone can change. The second one's
  inventory had a key made of quotes, angle brackets and an ampersand today,
  which is just what the rule against interning keys is for.

## Scope of v0.1

- Swagger 2.0 and OpenAPI 3.0, in JSON.
- Definers for services and requests, and requests as funcallable objects.
- URI templates as funcallable objects, all of RFC 6570.
- JSON request and response bodies; path, query and header parameters.
- Classes, inheritance, discriminators, maps, null and absent.
- API key, basic and bearer authentication, with credentials from files.
- HTTP requests and responses that can be inspected in full, and a request
  prepared without sending it.
- Sessions pinned to their host, and hosts with variables
  (`x-ms-parameterized-host`, server variables).
- Paging and long-running operations.
- Whole libraries, the batch tool, choice of operations, and a report of
  everything left out.
- API documentation in `docs/` and a cl-falsify suite in `tests/`, both from
  the first milestone on, and Bishop's four principles tested for every
  export.

**Out of scope for good: an HTTP client of our own.** Dexador does that work.

**Not in v0.1:** YAML, OpenAPI 3.1 and 3.2, forms and file uploads, XML,
cookies, callbacks, links, OAuth 2 sign-in, retries, streaming, and servers.
The generator says so for each place where a specification uses one, and leaves
out the operation if it can't work without it.

## Roadmap after v0.1

The README's aim is the whole of REST work in Common Lisp. These are the steps
from v0.1 towards that, each its own release:

- **v0.2, the rest of Azure's needs:** retries with `Retry-After`,
  `x-ms-paths`, form and binary bodies, one shared system for common types,
  taking up the wait for a long-running operation in a new process.
- **v0.3, the rest of OpenAPI:** 3.1 with JSON Schema 2020-12, then 3.2; YAML,
  through a reader in Lisp rather than a C library (nyaml is a candidate, not
  examined); `deepObject` and the other parameter styles.
- **v0.4, signing in:** OAuth 2 client credentials, authorization code with
  PKCE, device flow; token caches.
- **v0.5, long-lived clients:** reports of what changed between two API
  versions, with cl-structural-diff; streaming; multi-threaded use stated and
  tested.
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
- **Definers check at every compilation.** A mistake in the expander would reach
  every client, generated or not. So the expander is tested like the generator,
  by a checker that shares no code with it (F3.4).
- **Four Lisps, not seven.** A required Dexador has that price today. Clasp is
  the likeliest to come back, once a release has what cffi needs.
- **shasht needs care.** One of its settings is used beyond its documentation,
  and its faults in writing are only caught, not cured, by this library. If
  the fixes aren't taken upstream, ABCL stays a poor place for APIs that take
  decimals.
- **Pinning by default stops some honest APIs**, those that answer with a link
  to a second host, for example for a download. The error has to say plainly
  which host to add.
- **Little testing against real servers.** The tests use answers from memory,
  and the live check by hand reaches only the pet store. Calling Azure needs an
  account, so whether a client works against it, polling above all, stays
  unverified until someone tries it.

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
- **jzon for JSON.** It read all of 100,000 random decimals to the nearest
  double, and it reports a document event by event, so limits need no pass of
  their own. It has no guard against a large exponent either, and it doesn't load on
  CMUCL. This was the plan's earlier choice; Colin chose shasht.
- **A metaclass for schemas**, as json-mop has. Shorter classes, but slots with
  options of their own lean on the part of the metaobject protocol where
  implementations differ most. Requests use far less of it.
- **Plain `defgeneric` and `defmethod` for requests**, with no definers. This
  was the first version's recommendation. Every operator in a client would then
  be a standard one, and the expander wouldn't need its own checks. But a
  request would be only a function: nothing could ask it for its path or its
  service, and each client would repeat the same call.

## Uncertainties

- The survey is of metadata; see its limits there.
- Everything about LispWorks above comes from documents, not from a run.
- The counts are of keywords in files. They say what appears, not what matters
  most to users.
- Whether the first-fit rule for `oneOf` is good enough isn't known until it is
  tried on specifications that lean on it.
- The text of RFC 6570 couldn't be opened here. The trial template follows its
  public examples; the text has to be read in F3.1.
- Bishop's text and Microsoft's page on asynchronous operations were read
  through a tool that returns passages, not as whole documents.
- The trials of numbers used a few thousand random values for each Lisp. They
  show faults where there are some, and can't show that there are none. The
  smallest doubles, below about 2.2e-308, weren't settled on ECL, ABCL and
  Clasp.
- The timings were taken once, with four Lisps at work on one machine.
- The rules for long-running operations come from documents and from reading
  another client. They were not tried against a server.
- That the eight layers hold is a design claim. Nothing of them exists yet
  except the small experiments named above.

[az]: https://github.com/Azure/azure-rest-api-specs/tree/d49130cc3e6fc86478d425a683e240bca35df2a5
[az-guide]: https://github.com/Azure/azure-rest-api-specs/blob/d49130cc3e6fc86478d425a683e240bca35df2a5/documentation/Getting%20started%20with%20OpenAPI%20specifications.md
[az-req]: https://github.com/Azure/azure-rest-api-specs/blob/d49130cc3e6fc86478d425a683e240bca35df2a5/documentation/validation/typespec-requirement.md
[oas]: https://spec.openapis.org/oas/
[oas32]: https://learn.openapis.org/upgrading/v3.1-to-v3.2.html
[clhs-cl]: https://www.lispworks.com/documentation/HyperSpec/Body/11_abab.htm
[clhs-dg]: https://www.lispworks.com/documentation/HyperSpec/Body/m_defgen.htm
[rfc6570]: https://datatracker.ietf.org/doc/html/rfc6570
[ut-test]: https://github.com/uri-templates/uritemplate-test/tree/4171dac22aa67fc710b3f6df308a50bd08552986
[cut]: https://github.com/billitch/cl-uri-templates
[az-lro]: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/async-operations
[autorest-lro]: https://github.com/Azure/autorest/blob/8fa3a08bc04f33de785057ebfd44e58bd620312a/docs/extensions/readme.md
[az-poll]: https://github.com/Azure/azure-sdk-for-python/blob/57e33c3651516da481ac3f1f9a7297384deab0bc/sdk/core/azure-core/azure/core/polling/base_polling.py
[az-rust]: https://docs.rs/crate/azure_core/1.0.0/source/src/http/poller.rs
[cffi-clasp]: https://github.com/cffi/cffi/commit/787d3cd94404f85c0324b0f8d6b9c535fc091720
[jts]: https://github.com/nst/JSONTestSuite/tree/1ef36fa01286573e846ac449e8683f8833c5b26a
[bishop]: https://dl.ifip.org/db/conf/ifip11-8/ifip11-8-2013/BishopE11.pdf
[oas-ex]: https://github.com/OAI/learn.openapis.org/tree/e2a7747e4483544babff9210c1ac98e8ff667fae/examples
[ps2]: https://petstore.swagger.io/v2/swagger.json
[ps3]: https://petstore3.swagger.io/api/v3/openapi.json
[llthw]: https://github.com/thephoeron/LLTHW/blob/469f87c/book/1-01-07-style-guide.md
