# Property Tests for Parser

## Description
Add proptest properties for your parser or a template parser: round-trip, non-panic on arbitrary strings, and idempotence where applicable.

## Grading Rubric
- At least two proptest properties defined
- Properties run via cargo test
- CI runs clippy and fmt check
- README notes any Miri usage
