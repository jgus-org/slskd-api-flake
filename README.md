# slskd-api-flake

A Nix flake that provides [slskd-api](https://pypi.org/project/slskd_api/) (`slskd_api`), a Python client for [slskd](https://github.com/slskd-user/slskd), the Soulseek daemon.

## Outputs

- `overlays.default` — adds `python3Packages.slskd-api` to the package set you apply it to.
- `packages.<system>.update-version` and `packages.<system>.update-branches` — maintenance outputs.
- `checks.<system>.slskd-api` and `checks.<system>.formatting` — build and formatting checks.
- `formatter.<system>` — this repository's formatter.

## Consuming

```nix
pkgs = import nixpkgs {
  inherit system;
  overlays = [ inputs.slskd-api.overlays.default ];
};

python = pkgs.python3.withPackages (ps: [ ps.slskd-api ]);
```

The package requires Python 3.11 or newer. It is available on `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`.

See [LICENSE.md](LICENSE.md) for licensing and copyright, and [NOTICE.md](NOTICE.md) for the terms of upstream and distributed artifacts.
