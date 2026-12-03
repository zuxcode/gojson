# GoJSON — Software Development Roadmap

**Version:** 1.0  
**Status:** Active planning  
**Language:** Go  
**Specification:** RFC 8259  
**Architecture:** Lexer → Parser → Value Representation → Serializer

## 1. Purpose

This roadmap breaks GoJSON development into ordered phases, milestones, deliverables, and acceptance criteria. Development is incremental: understand the concept, design the component, implement it, test it, and review it before proceeding.

## 2. Development principles

- Implement JSON processing from first principles.
- Follow RFC 8259.
- Use idiomatic Go and the standard library.
- Do not use `encoding/json` for parsing, validation, or serialization.
- Keep components independently testable.
- Prioritize correctness before optimization.
- Return controlled errors rather than panicking on malformed input.
- Preserve numeric lexemes to avoid unnecessary precision loss.

## 3. Project structure

```text
gojson/
├── cmd/
│   └── gojson/
│       └── main.go
├── internal/
│   ├── lexer/
│   ├── parser/
│   ├── value/
│   └── serializer/
├── tests/
│   └── testdata/
├── go.mod
├── README.md
└── LICENSE
```

The core implementation will live under `internal/`. A public API can be exposed from the module root once its design has been validated.

## 4. Development phases

### Phase 01 — Project Foundation

**Objective:** Establish the Go project and development environment.

Tasks:

- [ ] Verify the Go installation.
- [ ] Initialize the Go module.
- [ ] Initialize the Git repository.
- [ ] Establish the initial package structure.
- [ ] Create `README.md`.
- [ ] Establish basic coding conventions.
- [ ] Verify that the project builds and tests execute.

Suggested commands:

```bash
mkdir gojson
cd gojson

go mod init github.com/zuxcode/gojson

mkdir -p cmd/gojson
mkdir -p internal/lexer
mkdir -p internal/parser
mkdir -p internal/value
mkdir -p internal/serializer
mkdir -p tests/testdata

git init
```

**Deliverable:** A functioning Go module with an established directory structure.

**Acceptance criteria:**

- [ ] `go.mod` exists and has the intended module path.
- [ ] Git repository is initialized.
- [ ] Initial package structure exists.
- [ ] `go test ./...` executes successfully.

### Phase 02 — JSON Grammar and Specification

**Objective:** Understand the language GoJSON must recognize before implementing it.

Tasks:

- [ ] Study RFC 8259.
- [ ] Understand JSON lexical grammar.
- [ ] Understand JSON syntactic grammar.
- [ ] Identify structural characters.
- [ ] Understand primitive values.
- [ ] Understand object and array grammar.
- [ ] Document valid and invalid JSON examples.
- [ ] Record decisions for duplicate object names and Unicode edge cases.

**Deliverable:** A documented JSON grammar reference.

**Acceptance criteria:**

- [ ] The six JSON value types are documented.
- [ ] Number grammar is understood.
- [ ] String escape rules are documented.
- [ ] Object and array grammar is documented.
- [ ] Valid and invalid examples are available for tests.

### Phase 03 — Token System

**Objective:** Design the representation of lexical tokens.

Tasks:

- [ ] Define `TokenType`.
- [ ] Define token constants for structural characters.
- [ ] Define token constants for strings, numbers, booleans, and null.
- [ ] Define the `Token` structure.
- [ ] Define source-position tracking.
- [ ] Decide whether token literals preserve raw source text.
- [ ] Write token model tests.

**Deliverable:** A complete and tested token model.

**Acceptance criteria:**

- [ ] Every JSON token category has a representation.
- [ ] Tokens can carry source location information.
- [ ] EOF is represented explicitly.
- [ ] Token definitions are documented and tested.

### Phase 04 — Lexer Implementation

**Objective:** Convert JSON source text into tokens.

Tasks:

| ID | Task |
|---|---|
| LEX-01 | Input initialization |
| LEX-02 | Character advancement |
| LEX-03 | Whitespace skipping |
| LEX-04 | Structural token recognition |
| LEX-05 | String recognition |
| LEX-06 | Number recognition |
| LEX-07 | Boolean recognition |
| LEX-08 | Null recognition |
| LEX-09 | EOF handling |
| LEX-10 | Invalid token detection |

Additional requirements:

- [ ] Recognize only JSON whitespace: space, tab, line feed, and carriage return.
- [ ] Reject unescaped control characters in strings.
- [ ] Validate JSON number syntax.
- [ ] Preserve number lexemes.
- [ ] Track byte offsets, lines, and columns consistently.
- [ ] Decide and document the handling of invalid UTF-8 input.

**Deliverable:** An incremental lexer that recognizes valid JSON tokens and reports lexical errors.

**Acceptance criteria:**

- [ ] All structural tokens are recognized.
- [ ] Strings, numbers, and literals are recognized.
- [ ] Whitespace is handled correctly.
- [ ] Invalid characters and malformed tokens return errors.
- [ ] Lexer unit tests pass.

### Phase 05 — JSON Value Representation

**Objective:** Establish the internal data model for JSON values.

Tasks:

- [ ] Define the six JSON types.
- [ ] Implement the `Value` representation.
- [ ] Implement safe value constructors.
- [ ] Implement type identification.
- [ ] Implement object representation.
- [ ] Implement array representation.
- [ ] Preserve numeric lexemes.
- [ ] Define object lookup behavior.
- [ ] Write value model tests.

Design considerations:

- Use an explicit tagged representation rather than unstructured `any` values.
- Keep invalid combinations of value fields inaccessible where practical.
- Initially use `map[string]Value` for objects.
- Document that Go map iteration does not preserve object key order.
- Decide duplicate-key behavior explicitly. The initial proposal is last-value-wins.

**Deliverable:** A reusable representation of all six JSON types.

**Acceptance criteria:**

- [ ] All JSON types can be represented.
- [ ] Nested values are supported.
- [ ] Numeric text can be preserved exactly.
- [ ] Constructors and accessors are tested.

### Phase 06 — Parser Foundation

**Objective:** Establish the recursive descent parser architecture.

Tasks:

- [ ] Define the parser structure.
- [ ] Connect the parser to the lexer.
- [ ] Implement token advancement.
- [ ] Implement token expectation helpers.
- [ ] Implement lookahead only where necessary.
- [ ] Implement `parseValue()`.
- [ ] Implement end-of-input validation.
- [ ] Establish a configurable maximum nesting depth.

**Deliverable:** A working parser foundation.

**Acceptance criteria:**

- [ ] Parser consumes tokens incrementally.
- [ ] Parser can dispatch based on token type.
- [ ] Unexpected tokens produce errors.
- [ ] A document must contain exactly one JSON value, followed only by permitted whitespace and EOF.

### Phase 07 — Primitive Value Parsing

**Objective:** Parse JSON primitive values.

Tasks:

- [ ] Parse strings.
- [ ] Parse numbers.
- [ ] Parse booleans.
- [ ] Parse null.
- [ ] Validate primitive token types.
- [ ] Test malformed primitive values.

**Deliverable:** A parser that successfully handles all primitive JSON values.

**Acceptance criteria:**

- [ ] Valid strings parse.
- [ ] Valid numbers parse without losing their original lexemes.
- [ ] `true` and `false` parse correctly.
- [ ] `null` parses correctly.
- [ ] Invalid primitive syntax is rejected.

### Phase 08 — Objects and Arrays

**Objective:** Implement recursive JSON structures.

Tasks:

- [ ] Implement object parsing.
- [ ] Implement array parsing.
- [ ] Handle empty objects.
- [ ] Handle empty arrays.
- [ ] Validate object keys.
- [ ] Validate colons and commas.
- [ ] Validate array separators.
- [ ] Reject trailing commas.
- [ ] Support nested objects.
- [ ] Support nested arrays.
- [ ] Support mixed nesting.
- [ ] Test duplicate object names according to the documented policy.

**Deliverable:** Complete JSON structural parsing.

**Acceptance criteria:**

- [ ] Objects and arrays parse correctly.
- [ ] Empty and nested structures are supported.
- [ ] Missing separators and trailing commas are rejected.
- [ ] Structural parser tests pass.

### Phase 09 — Unicode and Numeric Correctness

**Objective:** Handle string and number edge cases carefully.

Tasks:

- [ ] Validate UTF-8 input.
- [ ] Decode JSON string escape sequences.
- [ ] Handle `\uXXXX` escapes.
- [ ] Handle UTF-16 surrogate pairs.
- [ ] Define behavior for unpaired surrogates in accordance with RFC 8259 interoperability guidance.
- [ ] Validate numeric grammar.
- [ ] Preserve numeric precision.
- [ ] Test large integers and exponent notation.
- [ ] Test boundary cases for zero, negative zero, fractions, and exponents.

**Deliverable:** Reliable string and numeric handling.

**Acceptance criteria:**

- [ ] Valid escape sequences decode correctly.
- [ ] Surrogate pairs are handled correctly.
- [ ] Invalid escapes are rejected.
- [ ] Invalid number forms are rejected.
- [ ] Numeric lexemes are preserved without premature conversion.

### Phase 10 — Error Handling

**Objective:** Introduce consistent, informative errors.

Tasks:

- [ ] Define error categories.
- [ ] Implement structured lexical errors.
- [ ] Implement structured parse errors.
- [ ] Track byte offsets.
- [ ] Track line numbers.
- [ ] Track column numbers.
- [ ] Implement unexpected EOF errors.
- [ ] Implement syntax errors.
- [ ] Implement resource-limit errors.
- [ ] Support error inspection with standard Go error conventions.
- [ ] Test error positions and messages.

**Deliverable:** Predictable, location-aware error reporting.

**Acceptance criteria:**

- [ ] Errors identify their category.
- [ ] Errors report source position where available.
- [ ] Malformed input does not cause ordinary runtime panics.
- [ ] Errors can be inspected by callers.

### Phase 11 — JSON Serializer

**Objective:** Convert structured JSON values into valid JSON text.

Tasks:

- [ ] Serialize null.
- [ ] Serialize booleans.
- [ ] Serialize numbers.
- [ ] Serialize strings.
- [ ] Escape quotation marks and backslashes.
- [ ] Escape control characters.
- [ ] Serialize arrays.
- [ ] Serialize objects.
- [ ] Handle nested values.
- [ ] Detect invalid internal values.
- [ ] Test serialization output.

**Deliverable:** A serializer for all six JSON types.

**Acceptance criteria:**

- [ ] Every valid value type can be serialized.
- [ ] Output is valid JSON.
- [ ] Strings are escaped correctly.
- [ ] Number lexemes remain valid.
- [ ] Nested values serialize correctly.

### Phase 12 — Testing and Compliance

**Objective:** Verify correctness and robustness.

Tasks:

- [ ] Complete lexer unit tests.
- [ ] Complete value model tests.
- [ ] Complete parser unit tests.
- [ ] Complete serializer unit tests.
- [ ] Add integration tests.
- [ ] Add round-trip tests.
- [ ] Add native Go fuzz tests.
- [ ] Test malformed JSON.
- [ ] Test deeply nested input.
- [ ] Integrate JSONTestSuite.
- [ ] Benchmark lexer.
- [ ] Benchmark parser.
- [ ] Benchmark serializer.

Testing guidance:

- Compare semantic values in round-trip tests rather than raw JSON text, because object key order may differ.
- Treat JSONTestSuite cases according to their documented categories: valid, invalid, and implementation-defined.
- Establish a baseline before optimizing performance.

**Deliverable:** A tested JSON processing engine with documented compliance results.

**Acceptance criteria:**

- [ ] Unit and integration tests pass.
- [ ] Fuzz tests find no reproducible crashes.
- [ ] JSONTestSuite results are reviewed and documented.
- [ ] Benchmarks are available.

### Phase 13 — Public API

**Objective:** Expose the engine through a clean Go interface.

Proposed API:

```go
func Parse(input string) (Value, error)

func Marshal(v Value) ([]byte, error)

func Valid(input string) bool
```

Tasks:

- [ ] Finalize public value types.
- [ ] Implement `Parse`.
- [ ] Implement `Marshal`.
- [ ] Implement `Valid`.
- [ ] Review exported identifiers.
- [ ] Review package boundaries.
- [ ] Test the public API independently.
- [ ] Document API behavior and limitations.

**Deliverable:** A reusable Go library.

**Acceptance criteria:**

- [ ] Public API is small and coherent.
- [ ] Errors are returned consistently.
- [ ] Public API tests pass.
- [ ] Exported symbols are documented.

### Phase 14 — Documentation and Release

**Objective:** Prepare GoJSON for public use.

Tasks:

- [ ] Complete README.
- [ ] Document installation.
- [ ] Document public API.
- [ ] Provide usage examples.
- [ ] Document supported JSON specification.
- [ ] Document limitations and duplicate-key behavior.
- [ ] Document resource limits.
- [ ] Review test and compliance results.
- [ ] Prepare release notes.
- [ ] Tag `v1.0.0`.

**Deliverable:** GoJSON v1.0.0.

**Acceptance criteria:**

- [ ] Documentation is complete.
- [ ] Examples work.
- [ ] Tests pass.
- [ ] Known limitations are documented.
- [ ] Release is tagged.

## 5. Milestone summary

| Milestone | Expected result |
|---|---|
| M1 — Foundation | Go project initializes and builds |
| M2 — Grammar | JSON grammar is documented |
| M3 — Tokens | Token model is implemented and tested |
| M4 — Lexer | JSON tokens are recognized |
| M5 — Value Model | All six JSON types are representable |
| M6 — Parser Foundation | Recursive descent parser is operational |
| M7 — Primitives | Primitive values parse correctly |
| M8 — Structures | Objects, arrays, and nesting work |
| M9 — Correctness | Unicode and numbers are handled correctly |
| M10 — Errors | Structured errors are available |
| M11 — Serialization | JSON values serialize correctly |
| M12 — Verification | Tests and compliance checks are complete |
| M13 — API | Stable public library interface exists |
| M14 — Release | Documentation and v1.0.0 are ready |

## 6. Development standards

### Code quality

- Follow idiomatic Go.
- Keep functions focused.
- Prefer simple interfaces.
- Avoid unnecessary abstractions.
- Document exported identifiers.
- Keep implementation details private unless they are part of the public API.

### Testing

- Write tests alongside implementation.
- Use table-driven tests where appropriate.
- Test edge cases, not only successful inputs.
- Do not proceed with failing tests.
- Add regression tests for every discovered bug.

### Git workflow

Suggested commit conventions:

```text
feat(lexer): implement structural token recognition
feat(parser): implement primitive parsing
feat(value): introduce JSON value representation
fix(lexer): reject invalid number formats
test(parser): add nested object test cases
docs: document JSON grammar
```

## 7. Definition of Done

A component is complete when:

- Its responsibilities are implemented.
- Its interfaces are documented.
- Unit tests pass.
- Relevant edge cases are covered.
- Errors are handled appropriately.
- No unnecessary external dependency is introduced.
- Code follows Go conventions.

GoJSON is ready for its initial stable release when all PRD acceptance criteria and the agreed RFC 8259 compliance requirements have been satisfied.

## 8. Immediate implementation assignment

### Phase 01 — Project Foundation

Start by:

1. Creating the project directory.
2. Initializing the Go module.
3. Establishing the directory structure.
4. Creating the README.
5. Initializing Git.
6. Running `go test ./...`.

**Phase 01 is complete when the repository builds and the test command executes successfully.**

Do not implement the lexer yet. First establish the repository and understand the JSON grammar. Then design the token system before writing lexer logic.

---

**Engineering principle:** Every major part of the JSON processing pipeline must be implemented, understood, tested, and reviewed before introducing the next.
