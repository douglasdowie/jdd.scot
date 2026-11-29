# jdd.scot

[![Main](https://github.com/douglasdowie/jdd.scot/actions/workflows/main.yml/badge.svg)](https://github.com/douglasdowie/jdd.scot/actions/workflows/main.yml)

This is my wee bit of the internet (the domain being my initials). The website conforms to web standards and has an
underlying semantic structure. There is also metadata for search and sharing.

## Setup

First, install the website's dependencies.

```bash
npm install
```

## Scripts

### Build

After that, you build the website with the following command. This will output the result to the *_site* directory.

```bash
npm run build
```

### Lint

Lint the website's CSS using [Stylelint](https://stylelint.io) (there is also a command for auto-fixing issues).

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
