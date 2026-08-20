# Next.js static-export trailing-slash reproduction

This project reproduces a version-skew navigation with:

```ts
output: "export"
trailingSlash: true
```

The generated mixed deployment serves the home HTML from build A and the
`/target/` HTML/RSC payload from build B while retaining assets from both
builds.

## Run

```bash
pnpm repro:build
pnpm repro:serve
```

Open <http://localhost:8765/>, open the browser Network panel with Preserve log
enabled, and click `Open /target/`.

The link explicitly targets `/target/`. If the installed Next.js version is
affected, the build-ID mismatch performs a hard navigation to `/target`
without the configured trailing slash. The local server intentionally serves
directory indexes without redirecting so the pathname chosen by Next.js stays
visible.

The build command writes ignored artifacts to:

```text
.repro/out-a
.repro/out-b
.repro/out-mixed
```
