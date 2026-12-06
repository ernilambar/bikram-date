# Bikram Date

WordPress plugin that displays post dates in Nepali (Bikram Sambat).

It converts Gregorian dates to BS on output via the `get_the_date` and `get_the_time` filters, without changing the date stored in the database.

## Requirements

- WordPress 6.9+
- PHP 8.0+

## Installation

This plugin is distributed through [GitHub releases](https://github.com/ernilambar/bikram-date/releases).

1. Download `bikram-date.zip` from the latest release.
2. In WordPress, go to **Plugins → Add New → Upload Plugin** and select the zip.
3. Activate the plugin.
4. Configure it under **Settings → Bikram Date**.

## Settings

**Admin → Settings → Bikram Date**

| Option      | Values           | Default |
| ----------- | ---------------- | ------- |
| Language    | Nepali / English | Nepali  |
| Date Format | format string    | `d F Y` |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, coding conventions, and the quality gate.

## License

[GPLv2 or later](LICENSE)
