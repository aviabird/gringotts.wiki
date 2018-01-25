# Roadmap

## `v2.0.0-alpha`

* [`ISS`][iss#60] Change the argument order in `capture`.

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

# Past Releases

## [`v1.1.0-alpha`][tag-1_1_0_alpha]

* [`ISS`][iss#62] [`PR`][pr#71]
Deprecate use of `floats` for money amounts, introduce the `Gringotts.Money` protocol.
* [`ISS`][iss#80] [`PR`][pr#78]
Add a `Mix` task that generates a barebones gateway implementation and test suite.

[iss#62]: https://github.com/aviabird/gringotts/issues/62
[iss#80]: https://github.com/aviabird/gringotts/issues/80
[pr#71]: https://github.com/aviabird/gringotts/pulls/71
[pr#78]:https://github.com/aviabird/gringotts/pulls/78

## [`v1.0.2`][tag-1_0_2]

* Reduced arity of public API calls by 1
  - No need to pass the name of the `worker` as argument.
* New Gateways:
  - Trexle (it's actually a payment gateway integrator itself)

## [`v1.0.1`][tag-1_0_1]

* Improved documentation - made consistent accross gateways
* Improved test coverage

## [`v1.0.0`][tag-1_0_0]

* Initial public API release.
* Single worker architecture, config fetched from `config.exs`
* Supported Gateways:
  - Stripe
  - MONEI
  - Paymill
  - WireCard
  - CAMS

[tag-1_1_0_alpha]: https://github.com/aviabird/gringotts/releases/tag/v1.1.0-alpha
[tag-1_0_2]: https://github.com/aviabird/gringotts/releases/tag/v1.0.2
[tag-1_0_1]: https://github.com/aviabird/gringotts/releases/tag/v1.0.1
[tag-1_0_0]: https://github.com/aviabird/gringotts/releases/tag/v1.0.0
