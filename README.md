# jdd.scot

[![Main](https://github.com/douglasdowie/jdd.scot/actions/workflows/main.yml/badge.svg)](https://github.com/douglasdowie/jdd.scot/actions/workflows/main.yml)

This is my wee bit of the internet (the domain being my initials). It serves as my online profile.

## Setup

First, install the website's dependencies.

```bash
npm install
```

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
