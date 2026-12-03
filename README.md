# aug-console-test-client

Invented packages for Augmentable Console's tests (SafeIdea-LLC/aug-console). Nothing here is a real client's.

Each tag holds one invented package under `report/`, in the shape of contract `client-artifact-v1`, as
aug-console's `test/fixtures/` has it. The tests load them with
`npm run load -- <client> SafeIdea-LLC/aug-console-test-client <tag>`:

- `v2026-12-02T21-00Z`: Tidewater (`test/fixtures/tidewater/report` at aug-console 96e7484)
- `v2026-12-02T21-01Z`: Kestrel (`test/fixtures/kestrel/report` at aug-console 96e7484)
- `v2026-12-03T12-39Z`: Fieldnote, the skills and MCP App spikes' package (`test/fixtures/fieldnote/report` at
  aug-console 6aca866)

`main` holds only this file.
