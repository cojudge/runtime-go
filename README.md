# runtime-go

A Cojudge runtime plugin: run Go locally without Docker, using the official
Go 1.27 toolchain from [go.dev](https://go.dev/dl/).

```bash
cojudge plugin install cojudge/runtime-go
```

Checking answers on problems also needs the grader (`cojudge/runtime-java`),
which is installed alongside. The Playground works without it. Requires
Cojudge 0.14.10 or newer.

Go is downloaded at install time from `dl.google.com` (pinned,
sha256-verified); this repo only holds the manifest. Install runs a one-time
warm-up build so the first run is fast. Runs never download anything:
Cojudge sets `GOTOOLCHAIN=local` and `GOPROXY=off`.

Go is distributed under a [BSD-style license](https://go.dev/LICENSE).
