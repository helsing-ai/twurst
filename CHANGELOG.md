## [0.4.0] - 2026-12-09 - error, build, client, server

### Removed
- Client: the `reqwest-012` feature. Use `reqwest-013` instead.

### Changed
- Client: `TwirpHttpService` is now an alias for `Service<Request<TwirpRequestBody>> + Clone + Send + Sync + 'static` and cannot be implemented directly anymore. `poll_ready` and `call` are now made on the same service instance, fixing panics with middlewares like `ConcurrencyLimit` or `Buffer`.
- Client and server: ignore `Content-Type` parameters and case (e.g. `application/json; charset=utf-8`).
- Build: omit the package from routes of protos without a `package` statement (`/Service/Method` instead of `/.Service/Method`), as required by the Twirp spec.
- Build: allow deprecation warnings inside the generated impl of deprecated service clients.
- Server: return a Twirp `malformed` error (instead of `internal`) when the request body cannot be read, e.g. when it exceeds the body size limit.
- Server: `grpc_fallback` returns `UNIMPLEMENTED` instead of `NOT_FOUND`.

## [0.3.8] - 2026-11-26 - error, build, client, server

### Added
- Error: `Display` and `FromStr` implementations for `TwirpErrorCode` (with the new `UnsupportedTwirpErrorCode` parsing error).

### Changed
- Error: `dataloss` error code is now mapped to HTTP status 500 as required by the Twirp spec (it was 503).
- Error: `TwirpError` `Display` implementation now uses the Twirp snake case error code names.
- Client: map transport errors to more precise Twirp error codes (`deadline_exceeded`, `unavailable`, `malformed`...).
- Server: return a Twirp `bad_route` error when the wrong HTTP method is used.

## [0.3.7] - 2026-07-20 - build

### Changed
- Fix usage of `prost-reflect` `DescriptorPool` in nested inline modules.

## [0.3.6] - 2026-05-12 - build

### Changed
- Build: do not use the global `prost-reflect` `DescriptorPool` but setup one per `twurst_build` scope.
  This allows to have conflicting versions of the same protobuf file in different crates but means that two different crates won't share there reflection data anymore (important especially when `Any` is used).

## [0.3.5] - 2026-05-06 - client

### Added
- `TwirpCallBuilder` to customize headers in `twurst-client`

### Changed
- Multiple small deps bump (tokio ecosystem)

## [0.3.4] - 2026-04-07 - build

### Added
- `TwirpBuilder::skip_prost_reflect()` to enable custom `out_dir` support in `twurst-build`.

### Changed
- Bump MSRV to 1.86.
- Build: use `syn` and `quote` to parse and generate code in `twurst-build`.

## [0.3.3] - 2026-01-05

### Changed
- Added support for reqwest 0.13 (new feature on client crate).

## [0.3.2] - 2025-09-16

### Changed
- Ignore unknown fields in Twirp JSON payload instead of failing.

## [0.3.1] - 2025-09-03

### Changed
- mark `with_axum_request_extractor` as deprecated. Please use `with_default_axum_request_extractor` instead
- introduce `with_service_specific_axum_request_extractor` to specify the signature of some services more precisely

## [0.3.0] - 2025-08-14

### Changed
- upgrade to `prost` 0.14, `prost-reflect` 0.16 and `tonic` 0.14
- drop `twurst-error` features `tonic-012` and `tonic-013` in favor of `tonic-014`
- add dependency on `tonic-prost` (required now to use Tonic with Prost). It is needed explicitly when using `twurst-server` with the `grpc` feature
- bump MSRV to 1.85

## [0.2.2] - 2025-05-07

### Changed
- `prost-reflect`: now supporting both 0.14 and 0.15
- `tokio`: bump from 1.44.1 to 1.44.2

## [0.2.1] - 2025-03-26

### Changed
- Error: add feature `tonic-013` to support Tonic 0.13
- Server: use Tonic 0.13 instead of Tonic 0.12

## [0.2.0] - 2025-01-24

### Changed
- axum upgraded from 0.7 to 0.8
- feature `axum-07` as been removed in favor of feature `axum-08`
- converting back a `TwirpError` to `tonic::Status` when it as been built from a `tonic::Status` keep the status details
- `TwirpError::invalid_argument` now only takes a single error message argument

## [0.1.0] - 2024-12-26

### Added
- Error: `From` implementation from/to Tonic `Code` and `Status`.

### Changed
- Build: Removes the "grpc" feature and make it a build option named `with_grpc`.

## [0.0.3] - 2024-12-19

### Added
- Server: Streaming requests and responses in the gRPC router (but not in the Twirp router).
- Server: Nice error when calling streaming methods with Twirp.

### Changed
- Build: Streaming methods are silently ignored instead of failing the build.

## [0.0.2] - 2024-11-28

### Changed
- Server: do not insert the `fallback` directly in `axum` `Router`s,
  but provide `twirp_fallback` and `grpc_fallback` to let user set them easily.
- Build: do not shuffle the order of extractors.

## [0.0.1] - 2024-11-27

### Added
- First release for `twurst-error`, `twurst-client`, `twurst-server` and `twurst-build`
