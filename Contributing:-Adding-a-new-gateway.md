This purpose of this document is to help developers get started with adding new gateways to [Gringotts][gringotts].

## Project setup

### Library

* Clone the gringotts [repo][gringotts]
* Gateway file for eg. stripe.ex module name should be `Gringotts.Gateways.Stripe`

### Demo application

* Clone [example_repo][gringotts_example] to test the gateway implementation that you do.

Make this change to use your local setup, this example below assumes you have library and demo app in the same directory.

```elixir
  defp deps do
    [
      # {:gringotts, "~> 1.0"},
      {:gringotts, path: "../gringotts"}
    ]
  end
```

## Process 

* Public api is present in [gringotts.ex][gringotts.ex] file.
* This public api needs to be called from the applications and this doesn't change.
* [Worker][worker] is responsible for dispatching calls to gateway functions so have a look at that.

## Configuration

The example app needs to do some setup/configurations at their end to start testing. Check this example [here][config]

```elixir
  config :gringotts, Gringotts.Gateways.Stripe,
    adapter: Gringotts.Gateways.Stripe,
    secret_key: "sk_test_edkxVxJoAcveTRpNy4Sz0Rc0",
    default_currency: "USD"
```

## Methods to be implemented

This depends more on the gateway to be implemented but most gateways provide some common methods.
`authorize`, `purchase`, `capture`, `void`, `refund`, `store` & `unstore`.

Have a look at the [monei implementation][monie] for a better understanding of how these have to be implemented.

## Documentation

Elixir is documentation first language, whatever you put in the documentation in your gateway file goes directly in the documentation [here][docs]

### How to write documentation?
 
While we write detailed guidelines take a look at [monei implementation][monie].

[gringotts]: https://github.com/aviabird/gringotts
[gringotts.ex]: https://github.com/aviabird/gringotts/blob/master/lib/gringotts.ex
[gringotts_example]: https://github.com/aviabird/gringotts_payment
[config]: https://github.com/aviabird/gringotts_payment/blob/master/config/config.exs
[worker]: https://github.com/aviabird/gringotts/blob/master/lib/gringotts/worker.ex
[monie]: https://github.com/aviabird/gringotts/blob/master/lib/gringotts/gateways/monei.ex
[docs]: https://hexdocs.pm/gringotts/Gringotts.html