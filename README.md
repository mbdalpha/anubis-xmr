# Anubis XMR

An **unofficial, experimental fork** of [Anubis](https://github.com/TecharoHQ/anubis) that can ask visitors to mine a little [Monero](https://www.getmonero.org/) (XMR) for the site owner instead of doing the standard proof-of-work check.

This project is not affiliated with, endorsed by or supported by Techaro or the Anubis maintainers. Please don't send them bug reports or support requests about this fork.

> [!WARNING]
> Don't run this on a production site yet. It has been tested in Chromium on a desktop computer, but not with a real mining pool, phones, Firefox or Safari.

## How it works

1. A visitor reaches a page you protect with the `monero` challenge.
2. The page explains what mining is, who gets the money and what it costs them, then offers two equal buttons: **Mine Monero** and **Use the standard check**.
3. Visitors who agree solve a RandomX proof of work for your pool. Visitors who decline do the normal SHA-256 check. Both get the same access.

Visitors are always asked first, and there is no setting that skips the question. Mining stops when the check ends or the visitor leaves the page. If the pool is unavailable, everyone gets the standard check.

## It earns almost nothing

The estimate is about **$0.07 per million visitors who agree** at difficulty 8, and about $1.19 per million at the maximum difficulty of 12, before pool fees. See [how that is worked out](./docs/docs/admin/configuration/challenges/monero.mdx#earnings). Treat this as an experiment, not a way to pay for hosting.

Some antivirus tools and ad blockers may block or flag browser miners, even ones that ask first.

## Setup

There are no prebuilt releases of this fork. Official Anubis packages and container images don't include the `monero` challenge, so you need to [build it from source](./docs/docs/developer/local-dev.md).

Then add your pool and wallet to your policy file, and use the challenge in a rule:

```yaml
monero:
  pool: pool.example.com:3333
  tls: true # if your pool supports TLS on this port
  wallet: YOUR_MONERO_WALLET_ADDRESS

bots:
  - name: everyone-else
    path_regex: .*
    action: CHALLENGE
    challenge:
      algorithm: monero
      difficulty: 8
```

Read the [full guide](./docs/docs/admin/configuration/challenges/monero.mdx) before you start. It covers the required headers, difficulty, limits and privacy. Everything else works as in Anubis, which is documented at [anubis.techaro.lol](https://anubis.techaro.lol).

## Branches

- `feat/monero-challenge` is the default branch and has the Monero challenge.
- `main` is an unmodified copy of Anubis.

## Credits and license

Anubis is made by [Xe Iaso](https://github.com/Xe), Techaro and [its contributors](https://github.com/TecharoHQ/anubis/graphs/contributors). If it is useful to you, consider [sponsoring the original project](https://github.com/sponsors/Xe).

This fork keeps the original [MIT license](./LICENSE). The RandomX libraries it uses are BSD-3-Clause. See [their notices](./docs/docs/admin/configuration/challenges/monero.mdx#licenses).
