# homebrew-webmetadata

Homebrew tap for [`web-inspect`](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/sdk-python), a command-line tool for inspecting a URL's SEO score, HTTP security headers, detected tech stack, public contacts, and more, backed by the [Web Metadata Extractor API](https://webmetadataextractor.com/).

## Install

```bash
brew tap josejux/webmetadata
brew install web-inspect
```

## Usage

```bash
export WEBMETADATA_API_KEY=YOUR_RAPIDAPI_KEY  # free tier: rapidapi.com/josejuanjocoding/api/web-metadata-and-contact-extractor

web-inspect example.com --security
web-inspect example.com --seo
web-inspect example.com --tech-stack
web-inspect example.com --contacts
web-inspect example.com --links
web-inspect example.com --domain
web-inspect example.com --markdown > article.md
web-inspect example.com --extract --json
```

Self-hosting the [open-source backend](https://github.com/JosejuX/rapidapi-metadata-extractor) instead? Point the CLI at it with `--base-url http://localhost:8000` and skip `--key`.

## Source

`web-inspect` is the CLI entry point of the [`webmetadata-extractor`](https://pypi.org/project/webmetadata-extractor/) PyPI package. This tap just packages it (plus its Python dependencies) as a standalone Homebrew formula, so you don't need `pip` to use it.
