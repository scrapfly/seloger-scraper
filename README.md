<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-seloger-com-listing-real-estate-ads"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="SeLoger Scraper for Python. Property listings in France." width="100%">
  </picture></a>
</p>

# SeLoger Scraper for Python

Use `scrape_search` on a filtered results page. Pass the selected listing URLs to `scrape_property` for the property details.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-seloger-com-listing-real-estate-ads) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/seloger-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [seloger.py](seloger.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_property` | `urls` | None |
| `scrape_search` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "title": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "images": {"type": "array", "items": {"type": "string"}},
      "price": {"type": ["string", "null"]},
      "price_per_m2": {"type": "string"},
      "property_facts": {"type": "array", "items": {"type": "string"}},
      "address": {"type": ["string", "null"]},
      "agency": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_property</code> · brand, sections, contactSections</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "brand": {"type": "string"},
      "sections": {
        "type": "object",
        "properties": {
          "location": {
            "type": "object",
            "properties": {
              "address": {"type": ["object", "null"]},
              "isAddressPublished": {"type": "boolean"},
              "geometry": {"type": "object"}
            }
          },
          "description": {
            "type": "object",
            "properties": {
              "description": {"type": "string"},
              "texts": {"type": "array"},
              "headline": {"type": "string"}
            }
          },
          "hardFacts": {"type": "object"},
          "price": {"type": "object"},
          "features": {
            "type": "object",
            "properties": {
              "preview": {"type": "array"},
              "details": {"type": ["object", "null"]}
            }
          },
          "gallery": {
            "type": "object",
            "properties": {"images": {"type": "array"}}
          }
        }
      },
      "contactSections": {
        "type": ["object", "null"],
        "properties": {
          "id": {"type": "string"},
          "static": {
            "type": "object",
            "properties": {"phoneNumbers": {"type": "array"}}
          },
          "contactCard": {
            "type": "object",
            "properties": {
              "title": {"type": "string"},
              "subtitle": {"type": "string"},
              "phoneNumbers": {"type": "array"}
            }
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/seloger-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
