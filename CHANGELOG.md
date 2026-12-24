## [Unreleased] - ReleaseDate

### Changed

- `Builder::malloc`, `Builder::null`, and `Builder::swap` now take
  `libc::off_t` instead of `u64`.
  ([#17](https://github.com/asomers/mdconfig-rs/pull/17))

- `Builder::label` now accepts any type that implements `Into<String>`.
  ([#17](https://github.com/asomers/mdconfig-rs/pull/17))

### Fixed

- Fixed using paths and labels of exactly `PATH_MAX` length.
  ([#17](https://github.com/asomers/mdconfig-rs/pull/17))

## [0.2.2] - 2026-11-17

### Changed

- Widened the range of accepted versions of the nix crate.
  ([#16](https://github.com/asomers/mdconfig-rs/pull/16))

## [0.2.1] - 2026-03-16

### Changed

- Widened the range of accepted versions of the nix crate.  Also, raised MSRV
  to 1.85.0.
  ([#11](https://github.com/asomers/mdconfig-rs/pull/11))

## [0.2.0] - 2024-06-08

### Changed

- Changed how detach works.  Previously, detaching an `Md` no drop would not
  use the force flag, and would panic if the OS returned `EBUSY`.  Detaching
  with the force flag could only be done with `Md::destroy`.  But that was too
  failure-prone.  The problem is that a newly created `md` device will be
  asynchronously tasted by many other geom classes.  Any of those tasters can
  prevent it from being non-forcefully detached.  Since this library is
  frequently used for short-lived test programs, such failures are quite
  common.  The new behavior is the opposite: during drop the `md` device will
  be forcefully detached.  The only way to attempt a non-forceful detach is
  with `Md::try_destroy`.  This eliminates panics during drop as a result of
  `EBUSY`.
  ([#4](https://github.com/asomers/mdconfig-rs/pull/4))
