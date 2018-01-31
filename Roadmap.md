# Wishlist

* Utilities for `CreditCard` validations
  - Brand auto detection (offline)
  - Explicit CVV validation
  - AVS
* Abstract common `Connection` utils into a module (see [`ISS`][iss#2]).

[iss#2]: https://github.com/aviabird/gringotts/issues/2

# Planned Changes

## [`v2.0.0-alpha`][milestone-2_0_0_alpha]

* Remove the `payment_worker`.
* [`ISS`][iss#60] Change the argument order in `capture`.

[milestone-2_0_0_alpha]: https://github.com/aviabird/gringotts/milestone/2

[iss#60]: https://github.com/aviabird/gringotts/issues/60

## `v1.1.1-alpha`

* [`ISS`][iss#1] Redesign the [`Response`][response] struct.

[iss#1]: https://github.com/aviabird/gringotts/issues/1
[response]: https://github.com/aviabird/gringotts/tree/dev/lib/gringotts/response.ex

## [`v1.1.0`][milestone-1_1_0]

* [`ISS`][iss#49] Make it easy to switch from test URL to live URL
* Add a Getting Started guide

[iss#49]: https://github.com/aviabird/gringotts/issues/49

[milestone-1_1_0]: https://github.com/aviabird/gringotts/milestone/2

## [`v1.1.0-beta`][milestone-1_1_0_beta]

* Use the Money protocol in all gateways.
* [`ISS`][iss#5] Remove unused methods from `base.ex`.
* Improve mock test cases and add integration tests.
* Each `@moduledoc` must have a "TODO" section.

[iss#5]: https://github.com/aviabird/gringotts/issues/5
[milestone-1_1_0_beta]: https://github.com/aviabird/gringotts/milestone/1




