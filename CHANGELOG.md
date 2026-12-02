# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- The `binary` option has no effect anymore: responses are always decoded as UTF-8

### Fixed
- Reading a response no longer takes time quadratic in its size. The worker now reads the port output as binaries instead of charlists, so multi-megabyte responses no longer time out or use hundreds of megabytes of memory
- Unicode characters in responses are no longer garbled when the `binary` option is not given

## [3.2.0]

### Added
- Added `executable_path` configuration option to specify the Node.js binary instead of relying on `PATH`
- Added a `mix setup` alias that fetches deps, compiles, and installs the test JavaScript dependencies
- Added docs for `NodeJS.call/3` and `NodeJS.call!/3`

### Changed
- Timeouts now return `{:error, :timeout}` instead of `{:error, "Call timed out."}`. The timeout is enforced solely by the `GenServer.call`, and a worker that times out is killed and replaced rather than returned to the pool, so a blocked Node.js runtime can't be handed to the next caller

### Fixed
- Fixed a `CaseClauseError` crash in the worker when the Node.js process exited with a non-zero status

### Contributors
- @xtian
- @s3cur3
- @katafrakt

## [3.1.4]

### Fixed
- Fixed response cross-contamination between concurrent calls by correlating requests and responses with unique IDs
- Explicit pin-matching on the port when receiving messages

## [3.1.3]

### Added
- Added `debug_mode` configuration option to handle Node.js stdout/stderr messages
- Implemented proper `handle_info/2` callback to handle messages from Node.js processes
- Added safeguards to reset_terminal to prevent errors during termination with invalid ports

### Fixed
- Fixed "unexpected message in handle_info/2" errors when Node.js emits debug messages
- Fixed potential crashes during termination when a port becomes invalid

### Contributors
- @francois-codes for the initial implementation
- Revelry team for refinements

## [3.1.2]

### Changed
- fix #90 terminal corruption when running inside an iEx session

### Contributors
- @francois-codes for the fix
- @mrdotb and @Valian for contributing to the discussion


## [3.1.1]

### Changed
- add a minimal `package.json` alongside `server.js` to work with projects that specify a module type other than `commonjs`

### Contributors
- @Valian


## [3.1.0]

### Changed
- add support for JS that imports ESM modules (#84)

### Contributors
- @Valian


## [3.0.0]

This version is mainly a maintenance release to get all of the tooling and required language versions up-to-date so we can begin merging more substantive fixes and iterating on functionality.

### Changed
- update language support minimums to Elixir 1.12, OTP 24, and Node 18
- format code with the latest `mix format` settings
- replace Travis CI with GitHub Actions for CI/CD
- add `.dependabot.yml` config file
- remove coverage reporting
- upgrade dependencies

### Fixed
- fixed test error due to JS TypeError format change

### Contributors
- @quentin-bettoum


## [2.0.0]

### Added
- support for GenServer name registration to support multiple supervisors

### Changed
- updated Elixir requirements to 1.7

### Fixed
- `Task.async` and `Task.await` caller leaks with timeouts and worker crash
- `console.*` calls in JavaScript code no longer causes workers to crash
