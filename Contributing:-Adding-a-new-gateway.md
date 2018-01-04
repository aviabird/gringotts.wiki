This document would help developers get started with adding new gateways to Gringotts.

## Files to be created

* Gateway file for eg. stripe.ex module name should be `Gringotts.Gateways.Stripe`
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
* [worker](https://github.com/aviabird/gringotts/blob/master/lib/gringotts/worker.ex) is responsible for dispatching calls to gateway functions so have a look at that.

## Methods to be implemented

This depends more on the gateway to be implemented but most gateways provide some common methods.
`authorize`, `purchase`, `capture`, `void`, `refund`, `store` & `unstore`.

## Documentation

Elixir is documentation first language, whatever you put in the documentation in your gateway file goes directly in the documentation [here](https://hexdocs.pm/gringotts/Gringotts.html)

### How to write documentation?
 
While we write detailed guidelines take a look at [monei implementation](https://github.com/aviabird/gringotts/blob/master/lib/gringotts/gateways/monei.ex) file.
