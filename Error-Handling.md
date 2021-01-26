Welcome to the spaghetti wiki!

## Error Handling

Spaghetti uses boxing to handle and propagate errors. 
There is a general `SpaghettiError` covering most error cases to which errors arising in external crates are cast to. 
Note, there is a `ParseError` error solely for errors resulting from spaghetti's network protocol.

### Adding a new `Error` type

Option 1:
* Add variant to `SpaghettiError` enum in `common/error.rs`.
* Add variant to `impl Display`.

Option 2 (see `ParseError` in `common/frame.rs`): 
* Define struct and kind enum. 
* `impl std::fmt::Display for NewError`.
* `impl std::error::Error for NewError`.
* `impl From<NewError> for SpaghettiError`.

### Converting `AnotherCratesError` to `SpaghettiError`
* Add variant to kind enum `AnotherCrate(AnotherCratesError)`.
* Update `impl PartialEq for SpaghettiError`.

