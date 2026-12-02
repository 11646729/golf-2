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
