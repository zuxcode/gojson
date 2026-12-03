# GoJSON

A JSON parser and serializer written from scratch in Go.

GoJSON is a learning-focused software project that explores the internals of JSON processing: lexical analysis, recursive descent parsing, JSON value representation, validation, error reporting, and serialization.

> **Status:** Under development  
> **Specification target:** [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)  
> **Language:** Go

## Project goals

GoJSON aims to:

- Tokenize JSON source into a stream of meaningful tokens.
- Parse JSON using a recursive descent parser.
- Represent all six JSON value types: object, array, string, number, boolean, and null.
- Handle nested objects and arrays.
- Correctly process string escapes and Unicode.
- Validate JSON syntax and report useful errors.
- Preserve numeric lexemes to avoid unnecessary precision loss.
- Serialize JSON values back into valid JSON text.
- Provide a small, reusable Go API.
- Use automated tests, fuzzing, and compliance tests to verify correctness.

## Design principles

1. **From first principles:** Implement the core JSON processing engine rather than wrapping an existing JSON parser.
2. **Standards-oriented:** Follow RFC 8259.
3. **Separation of concerns:** Keep lexing, parsing, value representation, and serialization distinct.
4. **Correctness first:** Establish behavior with tests before optimizing.
5. **Idiomatic Go:** Prefer simple types, clear interfaces, and explicit error handling.
6. **Minimal dependencies:** Do not depend on third-party JSON parsing or serialization packages.

## Architecture

The planned processing pipeline is:

```text
             JSON source
                  |
                  v
          +---------------+
          |     Lexer     |
          | Source ->     |
          | Tokens        |
          +---------------+
                  |
                  v
             Token stream
                  |
                  v
          +---------------+
          |    Parser     |
          | Recursive     |
          | descent       |
          +---------------+
                  |
                  v
          +---------------+
          |  Value model  |
          | JSON values   |
          +---------------+
                  |
                  v
          +---------------+
          |  Serializer  |
          | Values ->    |
          | JSON text    |
          +---------------+
                  |
                  v
              JSON output
```

### Components

| Component | Responsibility |
|---|---|
| Lexer | Reads source text and recognizes JSON tokens |
| Parser | Validates token order and builds JSON values |
| Value model | Represents JSON objects, arrays, and primitive values |
| Serializer | Encodes JSON values as valid JSON text |

The parser is planned as a recursive descent parser. The lexer will provide tokens incrementally so the parser does not need to materialize the entire token stream first.

## Planned project structure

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
└── roadmap.md
```

The structure may evolve as implementation decisions are validated. Core packages initially live under `internal/`; the public library API will be finalized later.

## JSON support

The target is the JSON data model defined by RFC 8259.

| Type | Example |
|---|---|
| Object | `{"language":"Go"}` |
| Array | `[1, 2, 3]` |
| String | `"Hello, GoJSON"` |
| Number | `-12.5e2` |
| Boolean | `true` or `false` |
| Null | `null` |

Planned syntax handling includes:

- Nested objects and arrays.
- Empty objects and arrays.
- JSON whitespace.
- String escape sequences.
- Unicode escape sequences and surrogate pairs.
- Integer, fractional, and exponent number forms.
- Rejection of malformed syntax, including trailing commas and invalid number forms.
- Rejection of extra non-whitespace input after the root JSON value.

## Technical constraints

- **Language:** Go.
- **Core JSON implementation:** Written within this project.
- **Testing:** Go `testing` package and native fuzz testing.
- **Specification:** RFC 8259.
- **Third-party JSON dependencies:** None.

The standard library may be used for general-purpose utilities. `encoding/json` must not be used to implement parsing, validation, or serialization.

## Development roadmap

Development is organized into these phases:

1. Project foundation
2. JSON grammar and specification
3. Token system
4. Lexer implementation
5. JSON value representation
6. Parser foundation
7. Primitive value parsing
8. Objects and arrays
9. Unicode and numeric correctness
10. Error handling
11. JSON serializer
12. Testing and compliance
13. Public API
14. Documentation and release

See [roadmap.md](./roadmap.md) for tasks, deliverables, acceptance criteria, and milestones.

## Getting started

### Prerequisites

- A supported Go installation.
- Git.

Check your Go installation:

```bash
go version
```

### Clone the repository

After the repository has been published:

```bash
git clone https://github.com/<your-username>/gojson.git
cd gojson
```

Replace `<your-username>` with the GitHub account or organization that owns the repository.

### Run tests

```bash
go test ./...
```

### Run tests with the race detector

```bash
go test -race ./...
```

> GoJSON is under active development. The parser and serializer APIs are not yet stable, and usage examples will be added as the public API is implemented.

## Testing strategy

Testing will be performed at multiple levels:

- **Unit tests:** Test lexer, parser, value model, and serializer independently.
- **Integration tests:** Exercise the complete source-to-value-to-output pipeline.
- **Round-trip tests:** Parse and serialize JSON, then compare semantic values.
- **Fuzz tests:** Feed arbitrary input to parsing components and verify that malformed input produces controlled errors rather than panics.
- **Compliance tests:** Evaluate behavior against [JSONTestSuite](https://github.com/nst/JSONTestSuite), distinguishing valid, invalid, and implementation-defined cases.
- **Benchmarks:** Measure lexer, parser, and serializer performance before optimization.

## Engineering conventions

Use focused commits with descriptive messages. Suggested prefixes:

```text
feat(lexer): recognize structural tokens
feat(parser): parse primitive values
feat(value): add JSON value representation
fix(lexer): reject invalid number formats
test(parser): cover nested objects and arrays
docs: update project documentation
```

Write tests alongside implementation. Add regression tests for discovered bugs, document exported Go identifiers, and avoid optimizing without benchmark evidence.

## Project status

GoJSON is currently in its planning and foundation stage.

| Area | Status |
|---|---|
| Product requirements | Defined |
| Technical design | Proposed |
| Development roadmap | Defined |
| Project foundation | Pending |
| Token system | Pending |
| Lexer | Pending |
| Value representation | Pending |
| Parser | Pending |
| Serializer | Pending |
| Compliance testing | Pending |
| Stable public API | Pending |

## Contributing

This project is being developed incrementally. During development, changes should:

1. Have a clearly defined scope.
2. Follow the established architecture unless an intentional design change is documented.
3. Include relevant tests.
4. Pass `go test ./...`.
5. Include regression coverage when fixing a bug.

Architectural changes should be discussed and documented before they affect multiple components.

## License

The project license has not yet been selected. Add a `LICENSE` file before publishing a release.
