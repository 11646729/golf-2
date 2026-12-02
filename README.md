# golf-2

Second attempt at setting up golf-2

## Running the program

Open 2 Terminal Windows, cd to `frontend` in one and `backend` in the other.

Install dependencies the first time, and after any dependency change:

```
npm ci
```

Then in both windows:

```
npm start
```

The frontend serves on <http://localhost:3000>. The backend reads `EXPRESS_SERVER_PORT`
from `backend/.env` and falls back to 4000.

## Use npm, not yarn

This project is npm-only, and there is no `yarn.lock` here by design.

Both workspaces pin security fixes for transitive dependencies through npm's `overrides`
field — 34 entries in `frontend/package.json`, 17 in `backend/package.json`. Yarn does not
understand `overrides`; it only reads `resolutions`. A `yarn install` therefore discards
every one of those pins without warning and reinstalls the vulnerable versions, while
appearing to succeed.

`frontend/.npmrc` sets `legacy-peer-deps=true`, which this dependency tree requires: the app
runs React 18 while `@material-ui/core@4` and `antd@4` declare peers of React 16/17. Yarn
ignores that file as well.

`yarn start` does work as a bare script runner, since it just executes the same `start`
script — but reach for `npm` so there is one tool in play.

## The react-scripts patch

`frontend/patches/react-scripts+5.0.1.patch` is applied on install by `patch-package`, via a
`postinstall` script. Do not delete it: without it `npm start` exits immediately.

react-scripts 5.0.1 configures the dev server with `onBeforeSetupMiddleware`,
`onAfterSetupMiddleware` and a top-level `https` option. webpack-dev-server 5 removed all
three, so it rejects the options object outright. The patch moves those to `setupMiddlewares`
and `server`, preserving the original middleware order.

webpack-dev-server is deliberately held at 5.x by an override: every current advisory against
it is fixed only in the 5.x line, so going back to 4.x to regain compatibility would
reintroduce six moderate advisories plus a high one in `webpack-dev-middleware`.

## Why tar stays on 7.x

`backend/package.json` pins `tar` to `^7.5.24`, the highest 7.x release. Do not raise it to
8.x without reworking the two packages that use it — this was tried and reverted:

- `node-gyp` pipes `tar.extract()` as the final stage of a `pipeline()` when it downloads
  Node headers. tar 8's `extract()` returns a `Promise`, not a stream, so `node-gyp install`
  dies with `TypeError: extract needs input or file` and no native module can build.
- `sqlite3/deps/extract.js` calls `tar.extract({ sync: true, ... })`. tar 8 moved sync to
  separate `extractSync`-style exports, so `sync: true` is now an ignored unknown option and
  the call becomes async. Its cleanup step then runs too early and silently stops deleting
  SQLite's `VERSION` file, which breaks source builds on case-insensitive filesystems.

Neither node-gyp 13.1.0 nor the current sqlite3 has adopted tar 8, so there is no upstream
fix to wait on yet. `npm audit` reports 19 advisories against tar 7, every one of them fixed
only in 8.x. They are accepted deliberately: tar runs only at build time here, extracting
Node's official headers tarball (checksum-verified against `SHASUMS256.txt`) and the SQLite
amalgamation. No attacker-controlled archive passes through it.

`tar` appears in `npm audit` under more than one path because the override resolves it
separately under `node-gyp` and `sqlite3` rather than hoisting. That is one advisory counted
repeatedly, not several problems.

Revisit when node-gyp ships tar 8 support.
