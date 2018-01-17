# Roadmap

## `v1.1.0`

* [ISS][iss#62] [PR][pr#71]
Deprecate use of `floats` for money amounts, introduce the `Gringotts.Money` protocol.
* [ISS][iss#80] [PR][pr#78]
Add a `Mix` task that generates a barebones gateway implementation and test suite.

[iss#62]: https://github.com/aviabird/gringotts/issues/62
[iss#80]: https://github.com/aviabird/gringotts/issues/80
[pr#71]: https://github.com/aviabird/gringotts/pulls/71
[pr#78]:https://github.com/aviabird/gringotts/pulls/78

# Past Releases

## `v1.0.2`

* Reduced arity of public API calls by 1
  - No need to pass the name of the `worker` as argument.
* New Gateways:
  - Trexle (it's actually a payment gateway integrator itself)

## `v1.0.1`

* Improved documentation - made consistent accross gateways
* Improved test coverage

## `v1.0.0`

* Initial public API release.
* Single worker architecture, config fetched from `config.exs`
* Supported Gateways:
  - Stripe
  - MONEI
  - Paymill
  - WireCard
  - CAMS
