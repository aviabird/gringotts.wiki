# The structure of `gringotts`

`gringotts` is an OTP application and launches a [`worker`][src-worker] when it
is started. All calls made to the [API][docs] (ie, `Gringotts.*()` calls) are
serviced by this `worker`.

The merchants provide their authentication secrets for each of the Gateway they
use in the `Application` config. You can see an example of the
[`config/config.exs`][example-config] in the example repo.

> Currently, `gringotts` does not fetch the secrets from the system environment.

This information is picked by the `worker` and is added to the `opts` argument
under the `:config` key. Let's say `GatewayXYZ` gives the merchant an
`:api_key`, then the merchant would put this in his `config.exs`:

```elixir
config :gringotts, Gringotts.Gateways.GatewayXYZ,
    adapter: Gringotts.Gateways.GatewayXYZ,
    api_key: "merchant's_valuable_secret",
```

A call to
```elixir
Gringotts.purchase(GatewayXYZ, amount, card, foo: "bar")
```
will eventually hit the `GatewayXYZ` module
```elixir
GatewayXYZ.purchase(
    amount,
    card,
    [config: %{api_key: "merchant's_valuable_secret"},
     foo: "bar"]
)
```

So during development, we recommend adding a variable binding for the `opts`
argument:
```elixir
opts = [config: {auth_key: "your_secret_value"}] ++ other_opts
```
instead of providing this information in `gringotts/config/config.exs`. See
[Adding a new Gateway][wiki-new-gateway] for a concrete example.

--------------------------------------------------------------------------------

> **Where to next?**
> Wanna add a new gateway? Head to our [guide][wiki-new-gateway] for that.

[docs]: https://hexdocs.pm/gringotts/Gringotts.html
[example-config]: https://github.com/aviabird/gringotts_payment/blob/master/config/config.exs#L25
[src-worker]: https://github.com/aviabird/gringotts/blob/dev/lib/gringotts/worker.ex
[wiki-new-gateway]: https://github.com/aviabird/gringotts/wiki/Adding-a-new-Gateway
