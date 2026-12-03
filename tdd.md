# Technical Design Document (TDD)
## GoJSON — JSON Parser and Serializer Written in Go

**Document Version:** 1.0  
**Status:** Proposed  
**Based on:** GoJSON PRD v1.0  
**Language:** Go  
**Architecture:** Modular Lexer and Recursive Descent Parser  
**Specification:** RFC 8259

---

# 1. Introduction

## 1.1 Purpose

This document defines the technical architecture and implementation strategy for GoJSON.

It establishes the internal structure, component responsibilities, interfaces, data representations, parsing algorithms, error handling mechanisms, and testing requirements.

The purpose is to provide a consistent engineering blueprint before implementation begins.

## 1.2 Design Principles

The project will follow these principles:

1. **Separation of concerns:** Each component must have a clearly defined responsibility.
2. **Single responsibility:** Components should avoid unrelated operations.
3. **Standards compliance:** JSON processing must follow RFC 8259.
4. **Explicit error handling:** Errors must be returned rather than hidden or silently ignored.
5. **Type safety:** JSON values must have explicitly identifiable types.
6. **Precision preservation:** Numeric values must not lose precision unnecessarily.
7. **Testability:** Components must be independently testable.
8. **Idiomatic Go:** Prefer simple interfaces, composition, and standard Go error conventions.
9. **Minimal dependencies:** The JSON processing engine must be implemented without external JSON libraries.

---

# 2. System Architecture

## 2.1 Architectural Overview

GoJSON will use a multi-stage processing architecture.

```text
              JSON SOURCE
                   |
                   v
          +------------------+
          |      LEXER       |
          |                  |
          | Character Input  |
          | Token Recognition |
          +------------------+
                   |
                   v
             TOKEN STREAM
                   |
                   v
          +------------------+
          |      PARSER      |
          |                  |
          | Recursive Descent|
          | Syntax Validation|
          +------------------+
                   |
                   v
          +------------------+
          |   VALUE MODEL    |
          |                  |
          | Objects          |
          | Arrays            |
          | Strings           |
          | Numbers           |
          | Booleans          |
          | Null              |
          +------------------+
                   |
                   v
          +------------------+
          |   SERIALIZER     |
          |                  |
          | Value Encoding   |
          | String Escaping  |
          +------------------+
                   |
                   v
               JSON OUTPUT
```

## 2.2 Processing Pipeline

The processing pipeline consists of four primary stages.

| Stage | Input | Output |
|---|---|---|
| Lexer | JSON source | Tokens |
| Parser | Tokens | JSON value |
| Value Model | Parsed data | Structured representation |
| Serializer | JSON value | JSON text |

Each stage must operate independently through clearly defined interfaces or data contracts.

---

# 3. Technology Stack

| Component | Technology |
|---|---|
| Programming language | Go |
| Module management | Go Modules |
| Testing | Go testing |
| Fuzz testing | Go native fuzzing |
| Benchmarking | Go testing benchmarks |
| Version control | Git |
| Documentation | Markdown |
| JSON specification | RFC 8259 |

## 3.1 Dependency Restrictions

The following package must not be used for core JSON processing:

- `encoding/json`

This restriction applies to parsing, tokenization, validation, and serialization.

The following standard library packages may be used where appropriate:

- `io`
- `strings`
- `strconv` for carefully controlled numeric conversion or formatting
- `fmt`
- `errors`
- `unicode/utf8`
- `testing`

Using general-purpose standard library utilities does not violate the requirement to implement the JSON engine from scratch.

---

# 4. Project Structure

The proposed project structure is:

```text
gojson/
├── cmd/
│   └── gojson/
│       └── main.go
│
├── internal/
│   ├── lexer/
│   │   ├── lexer.go
│   │   ├── token.go
│   │   └── lexer_test.go
│   │
│   ├── parser/
│   │   ├── parser.go
│   │   ├── errors.go
│   │   └── parser_test.go
│   │
│   ├── value/
│   │   ├── value.go
│   │   └── value_test.go
│   │
│   └── serializer/
│       ├── serializer.go
│       └── serializer_test.go
│
├── tests/
│   ├── integration_test.go
│   └── testdata/
│
├── go.mod
├── README.md
└── LICENSE
```

## 4.1 Package Responsibilities

| Package | Responsibility |
|---|---|
| `lexer` | Character processing and token generation |
| `parser` | Syntax analysis and JSON structure construction |
| `value` | JSON value representation |
| `serializer` | JSON serialization |
| `cmd/gojson` | Optional command-line application |
| `tests` | Integration and end-to-end tests |

The core packages will reside under `internal/` during initial development.

The public API will be exposed through the module's root package when the library interface is established.

---

# 5. Lexer Design

## 5.1 Responsibility

The lexer converts raw JSON source text into a sequence of tokens.

It performs lexical recognition without attempting to understand the complete grammatical structure of JSON.

For example:

Input:

```json
{"name":"GoJSON","active":true}
```

Expected token sequence:

```text
LEFT_BRACE
STRING("name")
COLON
STRING("GoJSON")
COMMA
STRING("active")
COLON
TRUE
RIGHT_BRACE
EOF
```

## 5.2 Token Design

The lexer will use a dedicated token type.

Proposed definition:

```go
type TokenType uint8

const (
    Illegal TokenType = iota
    EOF

    LeftBrace
    RightBrace
    LeftBracket
    RightBracket
    Colon
    Comma

    String
    Number

    True
    False
    Null
)
```

Token representation:

```go
type Token struct {
    Type    TokenType
    Literal string
    Position Position
}
```

Source position:

```go
type Position struct {
    Offset int
    Line   int
    Column int
}
```

The token's `Literal` field contains the recognized source representation.

For example:

```text
Input:  "hello"
Type:   String
Literal: "hello"
```

The lexer must not confuse the source representation with the decoded string value. String decoding will happen as part of lexical processing or a clearly defined string-decoding helper.

## 5.3 Lexer Interface

Proposed interface:

```go
type Lexer interface {
    NextToken() (Token, error)
}
```

The concrete lexer will maintain its own input position and expose tokens incrementally.

This allows the parser to request tokens when needed rather than requiring the entire input to be tokenized in advance.

## 5.4 Lexical Recognition

The lexer must recognize:

| Category | Recognition |
|---|---|
| Structural characters | `{ } [ ] : ,` |
| Strings | Double-quoted sequences |
| Numbers | JSON numeric grammar |
| Boolean true | `true` |
| Boolean false | `false` |
| Null | `null` |
| Whitespace | Space, tab, LF, CR |
| EOF | End of source |

Only the four JSON whitespace characters are insignificant.

## 5.5 Number Recognition

The lexer must recognize numbers using the JSON grammar:

```text
number = [ minus ] int [ frac ] [ exp ]

int    = zero / ( digit1-9 *DIGIT )
frac   = decimal-point 1*DIGIT
exp    = e [ sign ] 1*DIGIT
```

Examples:

Valid:

```text
0
-0
123
-123
12.50
1e10
1.25E-4
```

Invalid:

```text
+123
01
.25
1.
1e
--10
```

The lexer must preserve the original numeric lexeme.

## 5.6 String Recognition

The lexer must recognize:

- Ordinary UTF-8 characters.
- Escaped quotation marks.
- Escaped backslashes.
- Escaped forward slashes.
- Control-character escapes.
- Unicode escape sequences.

Supported escapes:

```text
\"  \\  \/  \b  \f  \n  \r  \t  \uXXXX
```

Unescaped control characters within strings must be rejected.

Unicode surrogate pairs must be handled correctly when decoding escaped Unicode sequences.

---

# 6. Parser Design

## 6.1 Responsibility

The parser consumes tokens from the lexer and constructs a structured JSON value.

The parser will use recursive descent.

Each JSON grammatical production will have a corresponding parsing function.

## 6.2 Parser Interface

Proposed interface:

```go
type Parser interface {
    Parse() (value.Value, error)
}
```

The parser will maintain:

- Lexer reference.
- Current token.
- Lookahead token, if required.
- Parsing depth.
- Error information.

The parser should use minimal lookahead. A single current token and a controlled lookahead strategy are sufficient for JSON.

## 6.3 Parsing Functions

The parser will contain the following logical functions:

```go
func (p *parser) parseValue() (value.Value, error)

func (p *parser) parseObject() (value.Value, error)

func (p *parser) parseArray() (value.Value, error)

func (p *parser) parseString() (value.Value, error)

func (p *parser) parseNumber() (value.Value, error)

func (p *parser) parseBoolean() (value.Value, error)

func (p *parser) parseNull() (value.Value, error)
```

These are internal implementation functions rather than public API requirements.

## 6.4 Value Dispatch

The parser will inspect the current token and determine the appropriate parsing function.

Conceptually:

```text
parseValue()
    |
    +-- STRING       -> parseString()
    |
    +-- NUMBER       -> parseNumber()
    |
    +-- TRUE/FALSE   -> parseBoolean()
    |
    +-- NULL         -> parseNull()
    |
    +-- LEFT_BRACE   -> parseObject()
    |
    +-- LEFT_BRACKET -> parseArray()
    |
    +-- OTHER        -> syntax error
```

## 6.5 Object Parsing

JSON object grammar:

```text
object = begin-object
         [ member *( value-separator member ) ]
         end-object

member = string name-separator value
```

Example:

```json
{
    "name": "GoJSON",
    "version": 1,
    "active": true
}
```

Parsing sequence:

1. Expect a left brace.
2. Check for an empty object.
3. Expect a string key.
4. Expect a colon.
5. Parse the associated value.
6. Expect a comma or right brace.
7. Repeat until the object closes.

Trailing commas must be rejected.

Duplicate object names must not cause a syntax error because RFC 8259 does not prohibit them, although their interoperability is implementation-dependent.

The initial object representation will use last-value-wins semantics for duplicate keys, with this behavior documented.

## 6.6 Array Parsing

JSON array grammar:

```text
array = begin-array
        [ value *( value-separator value ) ]
        end-array
```

Example:

```json
[
    "Go",
    25,
    true,
    null,
    {
        "name": "GoJSON"
    }
]
```

Parsing sequence:

1. Expect a left bracket.
2. Check for an empty array.
3. Parse the first value.
4. Expect a comma or right bracket.
5. Continue parsing values until the array closes.

Trailing commas must be rejected.

## 6.7 Nested Structures

The parser must support recursive nesting.

Example:

```json
{
    "user": {
        "name": "Alfred",
        "projects": [
            {
                "name": "GoJSON",
                "language": "Go"
            }
        ]
    }
}
```

Object values and array elements may contain any valid JSON value.

The parser must implement a configurable maximum nesting depth to avoid uncontrolled recursion.

---

# 7. JSON Value Representation

## 7.1 Responsibility

The value package defines the internal representation of JSON data.

It must represent all six JSON types without relying on `interface{}` as an unstructured storage mechanism.

## 7.2 Type Representation

Proposed definition:

```go
type Type uint8

const (
    NullType Type = iota
    BooleanType
    NumberType
    StringType
    ArrayType
    ObjectType
)
```

## 7.3 Value Structure

A tagged value representation will be used.

Conceptually:

```go
type Value struct {
    Type   Type
    Bool   bool
    Number string
    String string
    Array  []Value
    Object map[string]Value
}
```

This is an initial design proposal, not a requirement to expose all fields publicly.

The implementation should prevent invalid combinations of fields where practical.

## 7.4 Number Representation

Numbers will initially be stored as their original JSON numeric lexemes.

Example:

```text
Input:  123456789012345678901234567890
Stored: "123456789012345678901234567890"
```

This avoids unnecessary precision loss associated with converting every JSON number to `float64`.

Numeric conversion can be provided separately through explicit accessor methods.

## 7.5 Object Representation

Objects will initially use:

```go
map[string]Value
```

This provides convenient key-based access.

The trade-off is that Go map iteration order is unspecified.

Consequently, serialized object key order will not be guaranteed in the initial implementation.

If source-order preservation becomes a requirement, an ordered object representation can be introduced later.

---

# 8. Serializer Design

## 8.1 Responsibility

The serializer converts structured JSON values into valid JSON text.

It must not depend on `encoding/json`.

## 8.2 Serializer Interface

Proposed interface:

```go
type Serializer interface {
    Marshal(v value.Value) ([]byte, error)
}
```

## 8.3 Serialization Rules

| JSON Type | Serialization |
|---|---|
| Null | `null` |
| Boolean | `true` or `false` |
| Number | Original valid numeric representation |
| String | Quoted and escaped string |
| Array | Comma-separated values in brackets |
| Object | String keys and values in braces |

## 8.4 String Escaping

The serializer must escape:

- Double quotes.
- Backslashes.
- Control characters.

It must produce valid UTF-8 JSON output.

## 8.5 Recursive Serialization

Nested arrays and objects will be serialized recursively.

Example:

Input value:

```json
{
    "name": "GoJSON",
    "features": [
        "lexer",
        "parser",
        "serializer"
    ]
}
```

The serializer must produce equivalent valid JSON.

Whitespace formatting is not semantically significant.

---

# 9. Error Handling Architecture

## 9.1 Error Categories

Errors will be separated into meaningful categories.

```go
type ErrorKind uint8

const (
    LexicalError ErrorKind = iota
    SyntaxError
    InvalidNumberError
    InvalidStringError
    InvalidEscapeError
    UnexpectedEOFError
    DepthLimitError
    SerializationError
)
```

## 9.2 Error Structure

Proposed structure:

```go
type ParseError struct {
    Kind     ErrorKind
    Message  string
    Position Position
}
```

The error type should implement Go's `error` interface.

## 9.3 Error Handling Rules

- Never silently ignore malformed tokens.
- Never silently repair invalid JSON.
- Return errors to the caller.
- Preserve the location of the original error.
- Avoid panics for ordinary malformed input.
- Support error inspection using `errors.As` where appropriate.

Example:

```text
SyntaxError:
Unexpected token '}'.
Location: line 3, column 12.
```

---

# 10. Public API Design

The library should provide a simple entry point while keeping implementation details private.

Proposed API:

```go
package gojson

func Parse(input string) (value.Value, error)

func Marshal(v value.Value) ([]byte, error)

func Valid(input string) bool
```

Potential future additions:

```go
func Unmarshal(input []byte, dst any) error

func MarshalIndent(v value.Value, prefix, indent string) ([]byte, error)
```

The initial release will prioritize the custom Value API.

Direct mapping into arbitrary Go structs is outside the initial scope.

The public API must be finalized after the internal value model is implemented and tested.

---

# 11. Testing Architecture

## 11.1 Unit Tests

Every package must have independent unit tests.

### Lexer

- Structural token recognition.
- String tokenization.
- Number tokenization.
- Literal recognition.
- Whitespace handling.
- Invalid characters.
- Invalid escapes.
- Unexpected EOF.

### Parser

- Primitive values.
- Empty arrays.
- Empty objects.
- Nested arrays.
- Nested objects.
- Mixed nested structures.
- Missing commas.
- Missing colons.
- Trailing commas.
- Invalid literals.
- Trailing input.

### Value

- Type identification.
- Value construction.
- Object access.
- Array access.
- Numeric representation.
- Nested value access.

### Serializer

- Primitive serialization.
- String escaping.
- Number serialization.
- Array serialization.
- Object serialization.
- Nested serialization.
- Invalid value handling.

## 11.2 Integration Tests

The complete processing pipeline must be tested.

```text
JSON Input
    |
    v
Lexer
    |
    v
Parser
    |
    v
Value
    |
    v
Serializer
    |
    v
JSON Output
```

A successful round trip must preserve JSON meaning.

Because object keys may be serialized in a different order, round-trip tests must compare semantic values rather than raw JSON strings.

## 11.3 Fuzz Testing

Go's native fuzzing framework will be used.

Important fuzz targets:

- Lexer input.
- Parser input.
- String decoding.
- Number recognition.
- Serializer.

The primary parser invariant:

For arbitrary input, parsing must either return a valid value or a controlled error, never panic.

## 11.4 Compliance Testing

The implementation should be evaluated against JSONTestSuite.

The test corpus includes:

- Valid JSON.
- Invalid JSON.
- Edge cases with implementation-dependent behavior.

---

# 12. Performance Considerations

Performance optimization will follow correctness.

Initial priorities:

1. Avoid unnecessary allocations.
2. Avoid repeatedly copying input strings.
3. Use incremental token generation.
4. Reuse internal buffers where appropriate.
5. Avoid unnecessary conversions between numeric representations.
6. Establish benchmarks for each major component.

Benchmarks:

```go
func BenchmarkLexer(b *testing.B)

func BenchmarkParser(b *testing.B)

func BenchmarkSerializer(b *testing.B)
```

Optimization must be guided by benchmark results rather than assumptions.

---

# 13. Resource Management and Safety

The implementation must consider:

- Maximum input size.
- Maximum nesting depth.
- Maximum token size.
- Maximum string size.
- Excessive array and object sizes.
- Invalid UTF-8 input.

The parser should expose configurable limits through parser options where practical.

Initial defaults should be conservative but documented.

---

# 14. Architectural Decisions

The following decisions establish the initial engineering direction.

| ID | Decision | Rationale |
|---|---|---|
| ADR-001 | Separate lexer and parser | Clear separation between lexical and grammatical analysis |
| ADR-002 | Recursive descent parser | Simple and suitable for JSON grammar |
| ADR-003 | Incremental token generation | Avoid unnecessary token collection |
| ADR-004 | Tagged JSON value representation | Explicit type identification |
| ADR-005 | Preserve numeric lexemes | Avoid premature precision loss |
| ADR-006 | Use Go maps for objects initially | Simple key-based access |
| ADR-007 | Return structured errors | Better debugging and API usability |
| ADR-008 | No external JSON dependencies | First-principles implementation |
| ADR-009 | Correctness before optimization | Reliable implementation |
| ADR-010 | Native Go testing and fuzzing | Standard tooling and reproducibility |

---

# 15. Implementation Sequence

Development must follow dependency order.

| Phase | Component | Completion condition |
|---|---|---|
| 1 | Project setup | Go module initialized |
| 2 | Token model | Token types and positions implemented |
| 3 | Lexer | All JSON tokens recognized |
| 4 | Value model | Six JSON types represented |
| 5 | Parser primitives | Strings, numbers, booleans and null parsed |
| 6 | Object parser | Objects parsed correctly |
| 7 | Array parser | Arrays parsed correctly |
| 8 | Nested parsing | Recursive structures supported |
| 9 | Unicode | Escape and surrogate handling complete |
| 10 | Errors | Structured error handling complete |
| 11 | Serializer | All JSON types serialized |
| 12 | Testing | Integration, fuzz and compliance tests |
| 13 | Public API | Stable library interface |
| 14 | Documentation | README and API documentation |

Each phase requires tests before proceeding.

---

# 16. Definition of Done

A component is considered complete when:

- Its responsibilities are implemented.
- Its public or internal interfaces are documented.
- Unit tests pass.
- Relevant edge cases are covered.
- Errors are handled appropriately.
- No unnecessary external dependency is introduced.
- Code follows Go conventions.

The project is ready for its initial stable release when all PRD acceptance criteria and RFC 8259 compliance requirements have been satisfied.

---

# 17. Final Engineering Direction

GoJSON will be developed as a modular JSON processing engine rather than a collection of parsing utilities.

Its architecture will emphasize:

- Lexical analysis.
- Recursive descent parsing.
- Explicit JSON value representation.
- Precision-aware numeric handling.
- Standards-compliant serialization.
- Structured error reporting.
- Comprehensive automated testing.

The implementation will proceed incrementally, with each architectural component understood, implemented, tested, and reviewed before introducing the next.

**Engineering principle: Every major part of the JSON processing pipeline must be implemented and understood from first principles.**