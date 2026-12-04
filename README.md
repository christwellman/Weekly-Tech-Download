# Weekly-Tech-Download

Highlights sifted through a selection of AI and tech newsletters, focused on what matters to me.

Each week a scheduled job reads the newsletters, keeps what is useful, and produces a public edition for the AI Tech Council meeting on Friday.

## Layout

```
index.html                     archive page listing every week (served by GitHub Pages)
prompt.md                      the job prompt (redacted: no personal context, label IDs or sender aliases)
<year>/
  W<week>-<friday-date>/
    gazette.html               the public edition, "The AI Tech Council Gazette"
    podcast-transcript.txt     plain-prose version written for two podcast hosts
```

Example: `2026/W49-2026-12-04/` holds the run for Friday, December 4, 2026 (ISO week 49).

## Weekly flow

1. Gather the last 8 days of issues from four newsletters (The Neuron, The Code, Ruben Hassid, AI Hero).
2. Read every thread in full, keep the useful items, drop sales and hype, and check time-sensitive claims against primary sources.
3. Deliver a private edition in chat (not stored here, it carries personal framing).
4. Build the public gazette and the podcast transcript, and save them in the week's folder.
5. Load the transcript into a NotebookLM notebook (needs the NotebookLM connector or the `nlm` CLI signed in).
6. Label and archive the threads that were read.

## Viewing the gazette

GitHub shows `.html` files as source. Turn on GitHub Pages (Settings, Pages, deploy from `main`, root folder) and open `https://christwellman.github.io/Weekly-Tech-Download/`. Each gazette then renders as a page.

## Design

The gazette and archive share one look: a centered Playfair Display masthead on a double-ruled date strip over warm newsprint (modeled on a classic newspaper CodePen), condensed grotesque headlines over a text serif, and one highlighter yellow. The pages were checked with the [Impeccable](https://github.com/pbakaus/impeccable) detector (`npx impeccable detect <file>`), which reports no findings.

## Notes

- Everything here is written in my own words with credit and links to public sources. No newsletter email bodies, Gmail links or sender aliases belong in this repo.
- To run the job, copy `prompt.md` and fill in the `<PLACEHOLDERS>` locally.
