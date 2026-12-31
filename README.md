# Extensions for Twigo

The extensions that [Twigo](https://github.com/twigo/twigo) offers on its Extensions page.
Each folder is one product: where its kinds stand in the side bar, how its objects are doing, and what an object's page says first.

An extension is data.
It is a file of declarations and [CEL](https://cel.dev) expressions that Twigo evaluates over what it has already read, so it runs no code and makes no request.
What it can change, such as a sync, is an action: Twigo shows the whole change and sends it only once you confirm.

## Add or change one

[Writing an extension](https://github.com/twigo/twigo/blob/main/docs/extensions.md) describes the format.
Write yours in `~/.config/twigo/extensions/<name>/`, where Twigo shows each save at once, and bring the folder here in a pull request.

- `examples/` holds an object of each kind that has a `health` or an `overview`, in each state the extension tells apart.
  Record them from a live cluster, since a field guessed from a type is often not there.
- An example is public, so record it from a cluster made for it, with no name, address or key of a real one.
- `version` grows with every change of `extension.yaml` or `icon.svg`, by [semver](https://semver.org): that is how Twigo knows to offer an update.
- `icon.svg` is the product's own logo.

The checker says what an extension makes of its examples:

```sh
cargo install --git https://github.com/twigo/twigo --locked twigo-extension
twigo-extension check --update <name>
```

Read what it wrote to `expected/`: that is what a person will see.

## How it reaches Twigo

A push to `main` checks every folder and publishes them as one file, <https://twigo.github.io/extensions/index.json>.
Twigo reads that file as its Extensions page opens, or a list of a kind that nothing describes, and not more often than once an hour.
It sends nothing but its own version, so nobody learns what you have installed.

## License

[Apache-2.0](LICENSE).
The logos and names are their projects' own.
