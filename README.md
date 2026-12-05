# KEBA KeEnergy API

<!--start-home-->
A Python library for the API of the KEBA KeEnergy Web HMI.

> **Note:** This is an unofficial library. It is not affiliated with or supported by KEBA or the manufacturer of your
> heat pump. For support, open an [issue](https://github.com/superbox-dev/keba_keenergy_api/issues/new/choose).

![coverage-badge](https://raw.githubusercontent.com/superbox-dev/keba_keenergy_api/main/coverage-badge.svg)

[![CI](https://github.com/superbox-dev/keba_keenergy_api/actions/workflows/ci.yml/badge.svg?branch=main)][workflow-ci]
![Typing: strict][typing-strict]
![Code style: Ruff][code-ruff]

[workflow-ci]: https://github.com/superbox-dev/keba_keenergy_api/actions/workflows/ci.yml
[typing-strict]: https://img.shields.io/badge/typing-strict-green.svg
[code-ruff]: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v1.json

## Getting started

```bash
pip install keba-keenergy-api
```

```python
import asyncio

from keba_keenergy_api import KebaKeEnergyAPI
from keba_keenergy_api.endpoints import System


async def main():
    async with KebaKeEnergyAPI(
        host="ap4400.local", username="test", password="test", ssl=True, verify_ssl=False
    ) as client:
        readings = await client.read([System.OUTDOOR_TEMPERATURE])
        print(readings[System.OUTDOOR_TEMPERATURE][0].value)


asyncio.run(main())
```

See [Usage](https://superbox-dev.github.io/keba_keenergy_api/usage) for more values and a shared session, and
[Migration](https://superbox-dev.github.io/keba_keenergy_api/migration) for the update from 2.x.

### ⚠️ Write warnings

Writing values outside the safe operating range can damage the heating system. Check `lower_limit` and `upper_limit`
of a reading and write values only as often as the Web HMI does, frequent writes wear out the flash memory. *Use at
your own risk!* Read the [write warnings](https://superbox-dev.github.io/keba_keenergy_api/usage#write-warnings) before
you write values.

<!--end-home-->

## Documentation

**[Read the documentation](https://superbox-dev.github.io/keba_keenergy_api/)** for usage, the API reference and errors.

## Changelog

The [changelog](https://superbox-dev.github.io/keba_keenergy_api/changelog) lists the new features, changes and fixes of
every release. Check it before you update.

<!--start-contributing-->

## Get involved

Found a bug or have an idea? [Open an issue](https://github.com/superbox-dev/keba_keenergy_api/issues/new/choose). Code
is welcome too, the [contribution guide](https://superbox-dev.github.io/keba_keenergy_api/contributing) shows how to
start.

<!--end-contributing-->

## Donation

<!--start-donation-->

I put a lot of time into this project. If you like it, you can support me with a donation.

[![GitHub Sponsors](https://img.shields.io/badge/GitHub-Sponsor-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)][sponsors]
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)][kofi]
[![PayPal](https://img.shields.io/badge/PayPal-Donate-003087?style=for-the-badge&logo=paypal&logoColor=white)][paypal]

[sponsors]: https://github.com/sponsors/superbox-dev
[kofi]: https://ko-fi.com/superbox
[paypal]: https://www.paypal.biz/superboxdev

<!--end-donation-->
