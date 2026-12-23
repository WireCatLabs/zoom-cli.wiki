# zm — Zoom meetings and transcripts for your AI agent

These wiki pages copy the [`docs/` folder](https://github.com/WireCatLabs/zoom-cli/tree/main/docs) on
every change to `main`, so an edit made here is overwritten. To fix a page, open a pull request against
`docs/`. Start with the [README](https://github.com/WireCatLabs/zoom-cli#readme).

Questions and ideas: [Discussions](https://github.com/WireCatLabs/zoom-cli/discussions). What changed in
each version: [releases](https://github.com/WireCatLabs/zoom-cli/releases). `zm` is part of
[WireCat](https://wirecat.dev).

Find what was said on any Zoom call, quote a decision with its original lines and get ready for the next call.
`zm`, the Zoom command-line tool, keeps your meetings on this computer and gives your AI agent a way to read them.
What it can read depends on your account's permissions and the transcripts Zoom saved.

<a id="one-minute-to-the-first-result" />

## Choose your starting point

*   **Read your hosted Zoom meetings:** [install and connect](installation). Reuse an existing
    app, including a team app available to you, or follow the complete app-creation steps.
*   **You already have VTT transcript files:** [import them](archive#downloaded-transcripts)
    without app creation or browser login.
*   **Meetings are already stored:** [search a passage](search), then connect your agent through
    [a skill or MCP](mcp).

<a id="where-to-go-next" />

## What you can do

*   Read available meeting metadata, participant sessions, transcripts and Zoom summaries.
*   Keep downloaded transcripts with correction history and source references.
*   Archive cloud audio/video/transcript files, verify checksums and resume supported transfers.
*   Search words or meaning and combine evidence with shared notes, tags, projects and people.
*   Read upcoming Zoom meetings and invitations; preview supported meeting changes before applying them.

The tool reads hosted meetings through Zoom's API or imports files you are allowed to obtain.
It does not join calls, start recording or generate missing Zoom transcripts. Its MCP connection
offers reads and writes, limited by the selected profile's permissions; see [MCP and skills](mcp).

## Get a useful first answer

After connection and ingestion, ask your agent:

```text prompt
Use zm CLI to find the latest meeting about Research Example. Give its date, participants actually recorded,
one decision and the passage supporting it. Tell me what information is missing.
```

Expect source references, not an uncited summary. Continue with [search and evidence](search),
or [back up recording files](archive#archive-cloud-recordings) if your priority is keeping the media.

How `zm` differs from other tools: [compared with other tools](compare).
