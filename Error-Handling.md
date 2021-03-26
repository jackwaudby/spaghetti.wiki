## Error Handling

Spaghetti uses boxing to handle and propagate errors. 
There are two errors: `FatalError` and `NonFatalError`.
`FatalError` causes the program to terminate. 
`NonFatalError` causes a transaction to abort.

### Adding a new `Error` type

Option 1:
* Add variant to `FatalError` or `NonFatalError` enum in `common/error.rs`.
* Add variant to `impl Display`.

Option 2 (see `ParseError` in `common/frame.rs`): 
* Define struct and kind enum. 
* `impl std::fmt::Display for NewError`.
* `impl std::error::Error for NewError`.
* `impl From<NewError> for NonFatalError/FatalError`.

### Converting `AnotherCratesError` to `SpaghettiError`
* Add variant to kind enum `AnotherCrate(AnotherCratesError)`.
* Update `impl PartialEq for SpaghettiError`.

