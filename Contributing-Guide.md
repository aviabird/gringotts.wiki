# Contributing to [`gringotts`][gringotts]

There are many ways to contribute to `gringotts`,

1. [Integrate a new Payment Gateway][wiki-new-gateway].
2. Expanding the feature coverage of (partially) supported gateways.
3. Moving forward on the [roadmap][roadmap] or on tasks being tracked in the
   [`next-release` project][project-nx-rel].

We manage our [projects][projects] closely so if you're a first time
contributor, look out for the [`good first issue`][first-issues] and the
[`hotlist: community-help`][ch-issues] labels on the [issues][issues] page.\
Also keep an eye on our "To Do" column in the [projects][projects].

The docs are hosted on [hexdocs.pm][hexdocs] and are updated for each
release. **You must build the docs locally using `mix docs` to get the bleeding
edge developer docs.**

:exclamation: ***Please base your work on the `dev` branch.***

[roadmap]: https://github.com/aviabird/gringotts/wiki/Changelog#roadmap

### PR submission checklist

Each PR should introduce a *focussed set of changes*, and ideally not span over
unrelated modules.

* [ ] Run the edited files through [credo][credo] and the Elixir
      [formatter][hashrocket-formatter] (new in `v1.6`).
* [ ] Check the test coverage by running `mix coveralls`. 100% coverage is not
      strictly required.
* [ ] If the PR introduces a new Gateway or just Gateway specific changes,
      please format the title like so,\
      `[<gateway-name>] <title>`

[gringotts]: https://github.com/aviabird/gringotts
[projects]: https://github.com/aviabird/gringotts/projects
[project-nx-rel]: https://github.com/aviabird/gringotts/projects/2
[issues]: https://github.com/aviabird/gringotts/issues
[first-issues]: https://github.com/aviabird/gringotts/issues?q=is%3Aissue+is%3Aopen+label%3A"good+first+issue"
[ch-issues]: https://github.com/aviabird/gringotts/issues?q=is%3Aissue+is%3Aopen+label%3A"hotfix%3A+community-help"
[hexdocs]: https://hexdocs.pm/gringotts
[credo]: https://github.com/rrrene/credo
[hashrocket-formatter]: https://hashrocket.com/blog/posts/format-your-elixir-code-now

# The structure of `gringotts`

`gringotts` is an OTP application and launches a [`worker`][src-worker] when it is
started. All calls made to the [API][docs] (ie, `Gringotts.*()` calls) are serviced by
this `worker`.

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

So during development, we recommend adding a variable binding for the `opts` argument:
```elixir
opts = [config: {auth_key: "your_secret_value"}] ++ other_opts
```
instead of providing this information in `gringotts/config/config.exs`. See
[Adding a new Gateway][wiki-new-gateway] for a concrete example.

[example-config]: https://github.com/aviabird/gringotts_payment/blob/master/config/config.exs#L25
[src-worker]: https://github.com/aviabird/gringotts/blob/dev/lib/gringotts/worker.ex

## Writing documentation

All our docs are inline and built using [`ExDocs`][exdocs]. Please take a look
at how the docs are structured for the [MONEI gateway][src-monei] for
inspiration.

[exdocs]: https://github.com/elixir-lang/ex_doc
[src-monei]: https://github.com/aviabird/gringotts/blob/dev/lib/gringotts/gateways/monei.ex

## Writing test cases

`gringotts` has mock and integration tests. We have currently used
[`bypass`][bypass] and [`mock`][mock] for mock tests, but we recommed using
[`mox`][mox] as it allows running tests asynchronously. Take a look at [MONEI's
mock tests][src-monei-tests] for inspiration.

--------------------------------------------------------------------------------

> **Where to next?**
> Wanna add a new gateway? Head to our [guide][wiki-new-gateway] for that.

[wiki-new-gateway]: https://github.com/aviabird/gringotts/wiki/Adding-a-new-Gateway
[bypass]: https://github.com/pspdfkit-labs/bypass
[mock]: https://github.com/jjh42/mock
[mox]: https://github.com/plataformatec/mox
[src-monei-tests]: https://github.com/aviabird/gringotts/blob/dev/test/gateways/monei_test.exs
[gringotts]: https://github.com/aviabird/gringotts
[docs]: https://hexdocs.pm/gringotts/Gringotts.html
