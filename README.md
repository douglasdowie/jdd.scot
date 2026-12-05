# jdd.scot

[![Main](https://github.com/douglasdowie/jdd.scot/actions/workflows/main.yml/badge.svg)](https://github.com/douglasdowie/jdd.scot/actions/workflows/main.yml)

This is my wee bit of the internet (the domain being my initials). It serves as my online profile.

## Setup

First, install the website's dependencies.

```bash
npm install
```

## Audit

Audit various important aspects of the website (these use external services):

* [Carbon footprint](https://www.websitecarbon.com/website/jdd-scot/)
* [HTML validity](https://validator.w3.org/nu/?doc=https%3A%2F%2Fjdd.scot%2F)
* [Privacy](https://themarkup.org/blacklight?url=jdd.scot)
* [Security](https://developer.mozilla.org/en-US/observatory/analyze?host=jdd.scot)

## Scripts

### Build

You build the website with the following command (it outputs to the *_site* directory).

```bash
npm run build
```

### Lint

Lint the website's CSS using [Stylelint](https://stylelint.io) (or autofix issues).

```bash
npm run lint
npm run lint:fix
```

### Start

[Start a local server](http://localhost:8080) during development (it will update as you code).

```bash
npm run start
```

### Test

Run the [tests](tests) (these are data safeguards).

```bash
npm run test
```
