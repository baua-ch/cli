# @baua/cli

Deploy an app your CI has built to [baua](https://baua.ch).

```sh
BAUA_TOKEN=bdt_… deno run -A jsr:@baua/cli@0 deploy dist --runtime node@26
```

The CLI uploads the directory, prints the build log and exits with `0` once the app runs.

Install it as a `baua` command:

```sh
deno install -g -A -n baua jsr:@baua/cli@0
baua deploy dist --runtime node@26
```

## Options

| Option | |
| --- | --- |
| `--runtime` | `node@22`, `node@24`, `node@26`, `deno@2`, `dotnet@8`–`10`, `binary`, `static` |
| `--start` | start command (needed for `dotnet` and `binary`) |
| `--preview` | deploy a preview with this name |
| `--project` | `org/name`, only with an API token |

`BAUA_TOKEN` is your project's deploy token. Node.js 24 or later, or Deno 2; no dependencies.

## Logs and errors

```sh
BAUA_TOKEN=baua_… baua logs --project acme/shop --follow
BAUA_TOKEN=baua_… baua errors --project acme/shop --since 7d --stack
```

`logs` prints the app's log lines (the newest 100, or `--since 1h`; `-f` keeps following). `errors` lists the exceptions your app reported through OpenTelemetry, grouped, with a link to the newest trace. Both read production, or a preview with `--preview <name>`, and need an API token (`baua_…`), not a deploy token. All commands: [console.baua.ch/docs/cli](https://console.baua.ch/docs/cli).

## Run locally with the app's variables

```sh
BAUA_TOKEN=baua_… baua run --project acme/shop -- node main.ts
BAUA_TOKEN=baua_… baua env pull --project acme/shop --preview pr-1   # writes .env
```

`run` starts the command after `--` with the app's environment variables, without writing them to disk; its exit code is the CLI's. `env pull` writes them to a new file only you can read (default `.env`, `--force` replaces one). Production, or the previews' values with `--preview <name>`; an API token, not a deploy token.

## Debug a preview

```sh
BAUA_TOKEN=baua_… baua debug --project acme/shop --preview feature/x --vscode   # restart with the debugger, tunnel, launch.json
BAUA_TOKEN=baua_… baua tunnel --project acme/shop --preview feature/x   # 127.0.0.1:9229, --port for another
```

`debug` restarts a preview with the debugger, waits until it runs, opens the tunnel and, with `--vscode`, adds an attach configuration to `.vscode/launch.json`; Ctrl+C closes the tunnel and restarts the preview without the debugger (`--keep` leaves it on). `tunnel` connects Chrome DevTools or VS Code on your computer to a preview that runs with the debugger (Node.js and Deno), through baua. It listens on `127.0.0.1` only and closes after 15 minutes without traffic, after 60 minutes or with Ctrl+C. An API token, not a deploy token: [console.baua.ch/docs/debugging](https://console.baua.ch/docs/debugging).

## GitHub Actions

```yaml
- uses: denoland/setup-deno@v2
- run: deno run -A jsr:@baua/cli@0 deploy dist --runtime node@26
  env:
    BAUA_TOKEN: ${{ secrets.BAUA_TOKEN }}
```

## Node.js without Deno

```sh
npm config set @jsr:registry https://npm.jsr.io
npm install --prefix ~/.baua @jsr/baua__cli@0
node ~/.baua/node_modules/@jsr/baua__cli/main.js deploy dist --runtime node@26
```

## Development

`npm install && npm test`. To release, raise the version in `jsr.json` and `main.ts`, merge, then tag main `v<version>` (with `git tag` and `git push --tags`, or as a release on GitHub): the **publish** workflow tests, publishes to JSR and makes the release if there is none.

MIT
