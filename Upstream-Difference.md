# Upstream Difference

How is this different from the upstream branch [Veradictus/Kaetram-Open](https://github.com/Veradictus/Kaetram-Open)?

## TypeScript

The first major difference is the codebase has been rewritten in [TypeScript](https://www.typescriptlang.org/), a strict syntactical superset of JavaScript.

## DevOps

Newly added DevOps which aims to shorten the systems development life cycle and provide continuous delivery with high software quality.

### CI/CD

For automated CI development, I used tools as

- [Jest](https://jestjs.io/) for testing and code coverage
- [Coveralls](https://coveralls.io/) for additional coverage
- [Travis CI](https://travis-ci.com/) for build testing on Linux
- [AppVeyor](https://www.appveyor.com/) for build testing on Windows
- [Codacy](https://www.codacy.com/) for automated code quality checks

## Automation

As if the [DevOps](#devops) wasn't enough lazy work...

New linters, formatters, and NPM scripts which include

- [ESLint](https://eslint.org/) to find and fix problems the JavaScript and TypeScript code
- [Prettier](https://prettier.io/) to automatically style code with preset rules
- NPM script `npm run setup` for no more manual configurations
