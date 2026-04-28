<p align="center">
  <img src="https://www.seven.io/wp-content/uploads/Logo.svg" width="250" alt="seven logo" />
</p>

<h1 align="center">seven SMS Bee for Beehive</h1>

<p align="center">
  Native bee for <a href="https://github.com/muesli/beehive">Beehive</a> that sends SMS messages via the seven gateway.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-teal.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Beehive-bee-yellow" alt="Beehive bee" />
  <img src="https://img.shields.io/badge/Go-1.18%2B-00add8" alt="Go 1.18+" />
</p>

---

## Features

- **Native Beehive Bee** - Compiled into the Beehive binary as a regular bee
- **Templated Messages** - Interpolate event payloads via Go template syntax (`{{.timestamp}}` etc.)
- **Multiple Recipients** - Comma-separate phone numbers, or reference seven contact-book groups

## Prerequisites

- Go 1.18 or newer to rebuild the Beehive binary
- A clone of [muesli/beehive](https://github.com/muesli/beehive)
- A [seven account](https://www.seven.io/) with API key ([How to get your API key](https://help.seven.io/en/developer/where-do-i-find-my-api-key))

## Installation

```bash
go get github.com/seven-io/beehive
```

Add the import to `hives.go`:

```go
import (
    // ...
    _ "github.com/seven-io/beehive"
)
```

Then download dependencies and recompile:

```bash
go mod download
make
```

## Configuration

Add a seven bee to your Beehive `conf.json`:

```json
{
  "Bees": [
    {
      "Name": "seven SMS Example Bee",
      "Class": "sevenbee",
      "Description": "A bee to demonstrate seven with Beehive",
      "Options": [
        { "Name": "api_key", "Value": "YOUR_SEVEN_API_KEY" },
        { "Name": "from",    "Value": "+490123456789" },
        { "Name": "to",      "Value": "+490123456789,+456789012345" }
      ]
    }
  ]
}
```

| Option | Description |
|--------|-------------|
| `api_key` | seven API key. [Sign up](https://www.seven.io/) and get one for free. |
| `from` | Sender ID. Up to 11 alphanumeric or 16 numeric characters. |
| `to` | Comma-separated recipient list. Phone numbers, contact-book entries or group names. |

## Usage

### Action: `sms`

Send an SMS. The `text` option supports event interpolation:

```json
{
  "Actions": [
    {
      "Bee": "seven SMS Example Bee",
      "Name": "sms",
      "Options": [
        {
          "Name": "text",
          "Type": "string",
          "Value": "The current time is {{.timestamp}}"
        }
      ]
    }
  ]
}
```

## Support

Need help? Feel free to [contact us](https://www.seven.io/en/company/contact/) or [open an issue](https://github.com/seven-io/beehive/issues).

## License

[MIT](LICENSE)
