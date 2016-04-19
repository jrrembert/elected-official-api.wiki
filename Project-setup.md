Instructions on setting up a project dev environment

## Installation

Instructions assume you have [Homebrew](http://brew.sh/), [Node](https://nodejs.org/en/), and [npm](https://www.npmjs.com/) installed.

```
$ git clone https://github.com/jrrembert/elected-official-api.git
$ npm install
```

## Start Mongo

In a dedicated terminal window:

```
$ brew install mongodb
$ cd /path/to/repo
$ mkdir -p ./data/db  # this can be whatever or wherever, but remember where it is and make sure user running mongod has r/w perms.
$ mongod --db-path path/to/data/db
```

## Run app

In another terminal window:

```
$ node ./src/app.js
```

## Tests

```bash
NODE_ENV=test mocha path/to/tests.py
```
