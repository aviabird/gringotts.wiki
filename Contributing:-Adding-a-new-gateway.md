This document would help developers get started with adding new gateways to Gringotts.

## Files to be created

* Gateway file for eg. stripe.ex module name should be `Gringotts.Gateways.Stripe`
* [worker](https://github.com/aviabird/gringotts/blob/master/lib/gringotts/worker.ex) is responsible for dispatching calls to gateway functions so have a look at that.

## Methods to be implemented

This depends more on the gateway to be implemented but most gateways provide some common methods.
`authorize`, `purchase`, `capture`, `void`, `refund`, `store` & `unstore`.

## Documentation

Elixir is documentation first language, whatever you put in the documentation in your gateway file goes directly in the documentation [here](https://hexdocs.pm/gringotts/Gringotts.html)

### How to write documentation? 
While we write detailed guidelines take a look at [monei implementation](https://github.com/aviabird/gringotts/blob/master/lib/gringotts/gateways/monei.ex) file.
