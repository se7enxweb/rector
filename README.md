<!-- 7x fork section -->
# se7enxweb/rector

**7x fork of [ibexa/rector](https://github.com/ibexa/rector) for the Exponential Platform DXP 5.x line**, maintained by
[7x](https://se7enx.com).

- Composer package `se7enxweb/rector`. It replaces `ibexa/rector`, so every package that requires the upstream name installs
  this fork instead.
- It requires 7x packages (`se7enxweb/*`) only, never the upstream `ibexa/*` names.
- Symfony comes from [7x Synergy](https://github.com/se7enxweb/synergy) `~7.4.28`, the 7x continuation of Symfony.
- PHP >=8.3 <8.8.
- Versions continue upstream's numbering with a fourth position: upstream 5.0.11 is followed by 5.0.11.1,
  5.0.11.2 and so on, so a 7x release always sorts above the upstream release it replaces.

```bash
composer require se7enxweb/rector:^5.0.11.1
```

Issues and pull requests: https://github.com/se7enxweb/rector. The upstream README follows unchanged.

---
<!-- /7x fork section -->

# Ibexa DXP Rector

This package is part of [Ibexa DXP](https://ibexa.co).

This package provides a set of [Rector](https://getrector.com/) rules to allow automatic upgrades between
[Ibexa DXP](https://ibexa.co) versions.

To use this package, [install Ibexa DXP](https://doc.ibexa.co/en/latest/install/) and follow installation instructions
below.

## Installation

```
composer require --dev ibexa/rector:^5.0
```

## Usage

1. Create `./rector.php` file in your project, with the following contents, adjusted to your project structure:
   ```php
   declare(strict_types=1);

   use Ibexa\Contracts\Rector\Sets\IbexaSetList;
   use Rector\Config\RectorConfig;

   return RectorConfig::configure()
                      ->withPaths(
                          [
                              __DIR__ . '/src', // see if it matches your project structure
                              __DIR__ . '/tests'
                          ]
                      )
                      ->withSets(
                          [
                              IbexaSetList::IBEXA_50->value // rule set for upgrading to Ibexa DXP 5.0
                          ]
                      )
   ;
   ```
2. Execute Rector
    ```
    php ./bin/rector process <directory>
    ```

## CONTRIBUTING

See [contribution guideline](./CONTRIBUTING.md) to learn how to add rules.

## COPYRIGHT

Copyright (C) 1999-2025 Ibexa AS (formerly eZ Systems AS). All rights reserved.

## LICENSE

This source code is available separately under the following licenses:

A - Ibexa Business Use License Agreement (Ibexa BUL),
version 2.4 or later versions (as license terms may be updated from time to time)
Ibexa BUL is granted by having a valid Ibexa DXP (formerly eZ Platform Enterprise) subscription,
as described at: https://www.ibexa.co/product
For the full Ibexa BUL license text, please see:
- LICENSE-bul file placed in the root of this source code, or
- https://www.ibexa.co/software-information/licenses-and-agreements (latest version applies)

AND

B - GNU General Public License, version 2
Grants an copyleft open source license with ABSOLUTELY NO WARRANTY. For the full GPL license text, please see:
- LICENSE file placed in the root of this source code, or
- https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
