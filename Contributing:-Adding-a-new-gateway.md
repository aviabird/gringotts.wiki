This purpose of document is to help developers get started with adding new gateways to Gringotts.

## Project setup

### Library

* Clone the gringotts [repo](https://github.com/aviabird/gringotts)
* Gateway file for eg. stripe.ex module name should be `Gringotts.Gateways.Stripe`

### Demo application

* Clone [example_repo](https://github.com/aviabird/gringotts_payment) to test the gateway implementation that you do.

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

* Public api is present in [gringotts.ex](https://github.com/aviabird/gringotts/blob/master/lib/gringotts.ex) file.
* This public api needs to be called from the applications and this doesn't change.
* [worker](https://github.com/aviabird/gringotts/blob/master/lib/gringotts/worker.ex) is responsible for dispatching calls to gateway functions so have a look at that.

## Configuration

The example app needs to do some setup/configurations at their end to start testing. Check this example [here](https://github.com/aviabird/gringotts_payment/blob/master/config/config.exs).

```elixir
  config :gringotts, Gringotts.Gateways.Stripe,
    adapter: Gringotts.Gateways.Stripe,
    secret_key: "sk_test_edkxVxJoAcveTRpNy4Sz0Rc0",
    default_currency: "USD"
```

## Methods to be implemented

This depends more on the gateway to be implemented but most gateways provide some common methods.
`authorize`, `purchase`, `capture`, `void`, `refund`, `store` & `unstore`.

Have a look at the [monei implementation](https://github.com/aviabird/gringotts/blob/master/lib/gringotts/gateways/monei.ex) for a better understanding of how these have to be implemented.

## Documentation

Elixir is documentation first language, whatever you put in the documentation in your gateway file goes directly in the documentation [here](https://hexdocs.pm/gringotts/Gringotts.html)

### How to write documentation?
 
While we write detailed guidelines take a look at [monei implementation](https://github.com/aviabird/gringotts/blob/master/lib/gringotts/gateways/monei.ex) file.
