## Deployment

1. `./build.sh`
2. `cd clients/web && npm install` if running for the first time (SST's build/dev commands shell out to `npm run ...` but don't install dependencies for you).
3. `./run_dev.clj` if running for the first time or 
`sst deploy` if SST is already running.

## Mock data

[create_mock_data.clj](create_mock_data.clj) populates the events table with mock events by calling `POST /events` on a deployed API. It needs [Babashka](https://babashka.org) (`bb`) and the `SS_API_TOKEN` environment variable.

**When starting the dev environment:**

```sh
SS_API_TOKEN=<token> ./run_dev.clj mock-data
```

This sets the `EventsApiToken` secret to your token, starts `sst dev`, and adds the mock data once the deploy finishes. Check `.sst/log/mock-data.log` for the result.

**Against an API that is already deployed:**

```sh
SS_API_TOKEN=<token> ./create_mock_data.clj [api-url]
```

The token must match the `EventsApiToken` secret of the stage you are populating. If you leave out `api-url`, the script uses `SS_API_URL`, then the `api` value in `.sst/outputs.json` (your most recent deploy).

The events have fixed IDs, so re-running the script overwrites them (including any edits you made to them) instead of adding duplicates. Dates are relative to today, so re-run it when the events are no longer upcoming.

## Unit tests
1. `cd <<folder with Cargo.toml>>`
2. `cargo test`

## Shared Package Docs

- Core functional helper docs (including `partial!` and `partial_right!`): [services/packages/base/README.md](services/packages/base/README.md)