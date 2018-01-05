Document is to help developers get started with adding new gateways to [Gringotts][gringotts].

Before you even get started with the implementation of your gateway, its highly recommended that you get yourself acquainted with PCI compliance resources [text][pci], [video][pic_vid].

Now the question you need to ask yourself is **can you implement this gateway such that the developer who wants to use this library does not have to take PIC compliance.**

It should be out goto approach. If that is not possible or difficult to implement then you can implement where lib user has to take PCI compliance.

### How to bypass PCI compliance

[This video][pic_bypass] explains very easily how to bypass the need for PCI compliance by not storing or passing card data to application server rather passing it to gateway(securion in this case) servers and getting a **token** in return and using it to make any further requests. This way you avoid any risk of credit card info theft in case of a breach on your servers.

Keep in mind while developing for this process you'll have to use some sort of method to get a token from the gateway server.

Some ways in which gateways give you tokens:-
* Opening a pop-up just like stripe does to authenticate your card info.
* Adding custom form as explained in this [video][pic_bypass]

## Project setup

### Library

* Clone the gringotts [repo][gringotts]
* The only file which you need to create in lib is the gateway file for eg. stripe.ex. Module name should be in this format `Gringotts.Gateways.Stripe`.
* All your code goes in this file.
* Create a corresponding test file for this gateway files eg. [monie test][test_sample]

### Demo application

* Clone [example_repo][gringotts_example] to test/develop the gateway implementation that you start working on.

Make this change to use your local setup to refer to you local copy of lib, this example below assumes you have library and demo app in the same directory.

```elixir
  defp deps do
    [
      # {:gringotts, "~> 1.0"},
      {:gringotts, path: "../gringotts"}
    ]
  end
```

## Library structure 

* Public api is present in [gringotts.ex][gringotts.ex] file.
* This public api needs to be called from the application which uses this lib and this doesn't change at least not by you in most cases.
* [Worker][worker] is responsible for dispatching calls to gateway(in this case your gateway) functions so have a look at that.

## Configuration

The example app needs to do some setup/configurations at their end to start testing. Check this example [here][config]

This examples shows what you need to set for `Stripe` gateway. You implementation would have differ in just the name `Stripe`.

```elixir
  config :gringotts, Gringotts.Gateways.Stripe,
    adapter: Gringotts.Gateways.Stripe,
    secret_key: "sk_test_edkxVxJoAcveTRpNy4Sz0Rc0",
    default_currency: "USD"
```

## Methods to be implemented

This depends more on the gateway you are developing but most gateways provide some common methods.
`authorize`, `purchase`, `capture`, `void`, `refund`, `store` & `unstore`.

Have a look at the [monei implementation][monie] for a better understanding of how these have to be implemented.

## Documentation

Elixir is documentation first language, whatever you put in the documentation in your gateway file goes directly in the documentation [here][docs]

### How to write documentation?
 
While we write detailed guidelines take a look at [monei implementation][monie].

Also, make sure you edit the [gateway feature matrix][gfmatrix]


[pci]: https://www.pcicomplianceguide.org/faq/
[pic_vid]: https://www.youtube.com/watch?v=jcJpVEv16pk
[pic_bypass]: https://youtu.be/vGKMcGE3oxk?t=2m10s
[gringotts]: https://github.com/aviabird/gringotts
[gringotts.ex]: https://github.com/aviabird/gringotts/blob/master/lib/gringotts.ex
[gringotts_example]: https://github.com/aviabird/gringotts_payment
[config]: https://github.com/aviabird/gringotts_payment/blob/master/config/config.exs
[worker]: https://github.com/aviabird/gringotts/blob/master/lib/gringotts/worker.ex
[monie]: https://github.com/aviabird/gringotts/blob/master/lib/gringotts/gateways/monei.ex
[test_sample]: https://github.com/aviabird/gringotts/blob/master/test/gateways/monei_test.exs
[docs]: https://hexdocs.pm/gringotts/Gringotts.html
[gfmatrix]: https://github.com/aviabird/gringotts/wiki/Gateway-feature-matrix