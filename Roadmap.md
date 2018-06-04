# Wishlist

* Utilities for `CreditCard` validations
  - Brand auto detection (offline)
  - Explicit CVV validation
  - AVS

* Improve our mock tests, see this [list of issues][revisits].

* Add integration tests using ExVCR and run them periodically on Travis, see
  this [list of issues][integration].

* Add support for hosted payment pages and improve the [demo app][demo] by listening
  for gateway webhook events.

[revisits]: https://github.com/aviabird/gringotts/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+%5BREVISIT%5D
[integration]: https://github.com/aviabird/gringotts/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+%5BIntegration-tests%5D
[demo]: https://gringottspay.herokuapp.com/

# Planned Changes

## [`v1.1.1`][milestone-1_1_0]

* [`ISS`][iss#49] Make it easy to switch from test URL to live URL
* Add a Getting Started guide

[iss#49]: https://github.com/aviabird/gringotts/issues/49
[milestone-1_1_0]: https://github.com/aviabird/gringotts/milestone/2

## [`v1.1.x`][milestone-1_1_x]

* [x] Use the Money protocol in all gateways.
* [x] [`ISS`][iss#5] Remove unused methods from `base.ex`.
* [ ] Improve mock test cases and add integration tests.

[iss#5]: https://github.com/aviabird/gringotts/issues/5
[milestone-1_1_x]: https://github.com/aviabird/gringotts/milestone/1

## `v1.2.0`

* [`ISS`][iss#127] Improve the [`Response`][response] struct.
* [`ISS`][iss#60] Change the argument order in `capture`.

[iss#127]: https://github.com/aviabird/gringotts/issues/127
[iss#60]: https://github.com/aviabird/gringotts/issues/60
[response]: https://github.com/aviabird/gringotts/tree/dev/lib/gringotts/response.ex
