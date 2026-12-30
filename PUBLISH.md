# Publish plan — zepa-sdk-go v0.3.0

Go has no registry upload: publishing = tagging `v0.3.0` on
`github.com/ZepaLang-Dev/zepa-sdk-go` main (which already carries
0.3.0). The module proxy (proxy.golang.org) latest is v0.2.0 today;
it and pkg.go.dev pick up v0.3.0 on first `go get` after the tag.

## Steps (Browser / GitHub web UI, per standing rule)
1. Push any pending doc fixes to main via Browser web UI (tree is
   already on main; web upload loses exec bits — no file here needs one).
2. Wait for CI (`.github/workflows/ci.yml`: gofmt check, `go vet`,
   `go test ./...`) green on main before tagging.
3. Create release/tag `v0.3.0` on that main commit (GitHub Releases
   UI), notes from CHANGELOG 0.3.0. Never move the tag afterwards.
4. Verify from a clean module:
   `go get github.com/ZepaLang-Dev/zepa-sdk-go@v0.3.0` and check
   https://pkg.go.dev/github.com/ZepaLang-Dev/zepa-sdk-go/zepa
   (indexing can lag; proxy fetch is the proof).
5. Real-binary integration check (not done in prep): point
   `Client.Binary` at released Zepa v2.14.0, run Check/Version.

## Versioning
Module path has no `/v2` suffix, so stay on v0.x/v1.x tags; a future
breaking v2 needs module path `.../zepa-sdk-go/v2`.
