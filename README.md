# Schema Generator

A single page tool that writes Schema.org JSON-LD for any URL. It scrapes the page, then uses Claude to build markup for the schema type you pick. There is no backend and nothing to install.

**Live demo:** https://brandvoxx.github.io/schema-generator/

![Schema Generator interface](docs/screenshot.jpg)

## What it does

- Scrapes the target URL with Jina Reader (free) or Firecrawl
- Can also scrape the About and Contact pages for more business facts
- Can run a SERP check through DataForSEO
- Generates JSON-LD with the Anthropic API
- Shows the result as raw JSON-LD or a ready `<script>` tag, with a copy button
- Links to Google's Rich Results Test and the Schema.org validator

## Schema types

| Group | Types |
| --- | --- |
| Local business | Local Business, Restaurant, Medical, Dentist, Legal Service, Home and Construction, Financial Service, Retail Store, Hotel and Lodging, Auto Dealer, Real Estate, Beauty Salon, Fitness |
| Organization | Organization, Corporation, Educational, Non-Profit |
| Content | FAQ Page, Article, Blog Post, How-To, Recipe, News Article |
| E-commerce | Product, Item List |
| People and events | Person, Event, Service |
| Technical | Website with Search, Breadcrumb, Software App, Video |

## How to use it

1. Open the [live demo](https://brandvoxx.github.io/schema-generator/), or download `index.html` and open it in a browser.
2. Add your Anthropic API key. Firecrawl and DataForSEO credentials are optional.
3. Enter the target URL, pick a schema type and choose your data sources.
4. Select Generate Schema, then copy the result and test it.

## API keys and privacy

The page calls the Anthropic, Jina, Firecrawl and DataForSEO APIs straight from your browser. Keys are saved in your browser's localStorage, so clear them on a shared computer.

## License

MIT. See [LICENSE](LICENSE).
