# Contributing to Bikram Date

Bug reports, feature requests, translations, and pull requests are welcome. For bugs, search [existing issues](https://github.com/ernilambar/bikram-date/issues) first and include your WordPress/PHP versions, steps to reproduce, and the dates involved.

## Setup

Requires PHP 8.0+, [Composer](https://getcomposer.org/), Node.js, and [pnpm](https://pnpm.io/) 12+.

```bash
git clone https://github.com/ernilambar/bikram-date.git
cd bikram-date
pnpm install
composer install
```

`build/` and `vendor/` are generated and gitignored. Run `pnpm run build` after changing `src/`.

## Conventions

- PSR-4: `Nilambar\BikramDate\` maps to `app/`; use `use` imports, never inline FQNs.
- Guard every PHP file with `defined( 'WPINC' ) || die;`.
- Read settings via `Core\Option::get( 'key' )`, not `get_option()`.
- Wrap strings in `__()` / `_e()` with the `bikram-date` text domain.
- Keep `@wordpress/prettier-config` and the PHPCS ruleset; don't add custom formatter configs.

## Commands

| Command               | Purpose                                |
| --------------------- | -------------------------------------- |
| `composer run lint`   | PHP syntax check + PHPCS               |
| `composer run format` | Auto-fix PHP with PHPCBF               |
| `composer run pot`    | Regenerate `languages/bikram-date.pot` |
| `composer run po`     | Update `.po` files from the template   |
| `composer run mo`     | Compile `.mo` files                    |
| `pnpm run build`      | Build `src/` into `build/` with Vite   |
| `pnpm run format`     | Format JS/CSS/JSON with Prettier       |

## Pull requests

Branch from `main`, keep each PR focused, and link the related issue. Before submitting, run:

```bash
composer run format
composer run lint
pnpm run format
pnpm run build
```

Update `readme.txt` for user-facing changes, don't commit generated directories, and mention any manual testing.

## License

Contributions are licensed under [GPLv2 or later](LICENSE).
