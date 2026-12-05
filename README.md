# Arbiterer examples

A Zensical site for [Arbiterer](https://github.com/sonolink/arbiterer) documentation and examples.

## Run with Docker

```sh
docker compose up
```

Open [localhost:8000](http://localhost:8000). Zensical rebuilds the preview as you edit.

## Build the site

To rebuild the static output in `site/`:

```sh
docker compose run --rm --user "$(id -u):$(id -g)" docs build --clean
```

## License

Apache License 2.0. See the [License File](LICENSE).

<br>

<p align="center">
 <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" />
</p>

<p align="center">
        <i><code>&copy; 2026 <a href="https://github.com/sonolink">SonoLink Development Team</a></code></i>
</p>
