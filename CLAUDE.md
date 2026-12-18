# Project rules for Claude

## What this is

EnvironmentDataMeasurementSystem connects an ESP8266 / NodeMCU with a DHT22 and an LM35 sensor to a
server that stores the readings in a database. It has two independent parts. `Readme.md` is the full
setup guide.

- `EnvironmentMeasurement/`: the Arduino side. `EnvironmentMeasurement.ino` reads the sensors and
  posts them, `EnvironmentPost.cpp` / `EnvironmentPost.h` do the HTTPS post. Flashed with the Arduino
  IDE, cannot be built on a desktop.
- `environmentsystem/`: the server side, a Sails.js (Node.js) application with a Swagger API. The API
  lives under `api/`, the configuration under `config/`, the build is driven by Grunt. The committed
  SSL files in `config/ssl` are dummies.

## Building and running

- Arduino part: open the `.ino` in the Arduino IDE with the ESP8266 package, adjust Wifi and server,
  flash it.
- Server part: inside `environmentsystem`, `npm install`, then run with Sails (`npm start`) or the
  committed Docker file. The readme lists every host, secret and credential that has to be set first.

**Never commit real Wifi credentials, session secrets, basic auth credentials or real SSL keys.** The
repository ships placeholders and dummy certificates, keep it that way.

## Known quirks

- **The Node side is old and pins old dependencies.** `package.json` pins Sails 1.2, old Grunt
  plugins and a `snyk` protect step. Do not bulk upgrade it as a side effect of another change, it is
  a working snapshot of that era.
- **The SSL files in `config/ssl` are intentional dummies.** The readme explains how to generate real
  ones locally, they never get committed.
- **Two toolchains in one repository.** A change usually touches only one of the two parts, say which
  in the commit message.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
