# Decisions

Every question the project has answered, newest first.

| | Question | Decision | Date |
|---|---|---|---|
| Q-20 | How should names and links read in a 2D drawing at any zoom? | Names scale with their things, never blown up; where they overlap, the things with the most links are named first and a bit larger. Hide labels too small to read is off by default. Each link stops at its things' outlines, aimed at their middles, never running over a thing. | 2 Nov 2026 |
| Q-18 | How should a person make a conditional formatting rule without typing a test? | In three plain steps: find (lists the graph fills), show them with (colour, badge and line samples, with a preview) and call it. It counts what it finds as it is built, offers quick starts from the data, and opens saved rules to change them. | 1 Nov 2026 |
| Q-19 | How should people edit and add things inside every view, not only in the text? | One shared way for every view: a small editor beside the selected thing, F2 to rename in place, Insert and Shift+Enter to add (Tab stays for moving the focus), Delete, a handle to drag links, cells and cards edited in place, a quick line, and Expand with AI as a proposal. Double click starts no edit, so the click rule holds. | 1 Nov 2026 |
| Q-17 | How should people explore a graph as a mind map from one thing, and where do its controls go? | One shared exploration for every view, opened a branch at a time, in all six shapes, with faint dashed cross-links. Its dials sit on screen in a sidebar, a strip on phones. Saving waits until it has been used. | 31 Oct 2026 |
| Q-11 | How is the CRDT interface designed for several editors on desktop and phone, and how does the canonical text map to the Automerge document? | Each note is one Automerge text, with stable anchors on its blocks and statements (option C). Every editor, desktop, phone or AI, opens, edits, follows and anchors a note through one interface, and each device writes only its own change file. | 28 Oct 2026 |
| Q-12 | The owner's open points on the five-layer stack, theming and the list of views: which parts stay? | All stay (option B): the five layers, the theme graph and all 12 views. The view picker shows six by default, force, timeline, matrix, tree map, radial and ego, and the rest under More views. | 28 Oct 2026 |
| Q-01 | How does the graph mesh connect to external AI tools: through MCP, an API, or file export? | Through MCP: a local MCP server built from the library release, with an MCP App for drawing graphs and taking decisions in Claude (mcp_app); an API or file export may follow. | 19 Oct 2026 |
| Q-14 | Are permission-bearing types excluded from automatic apply? The recommended answer is yes, always reviewed. | Yes, and more: no AI write applies by itself. A person always applies it, and the score only sorts the review queue (ai_write_scoring). | 19 Oct 2026 |
| Q-02 | How is the open-source library distributed and versioned? | GitHub releases only, with semantic version tags, and never npm (lib_github_release). | 16 Oct 2026 |
| Q-03 | Is provenance stored as graph history or as separate metadata? | A separate append-only log beside the notes, which the engine loads as graph data, so history can be queried. | 16 Oct 2026 |
| Q-04 | Do the display surfaces query the engines live, or work from exported snapshots? | Live on the owner's own devices, while web and corporate views get exported snapshots filtered by the boundary rules. | 16 Oct 2026 |
| Q-05 | Which graph backend: SQLite, an embedded graph database, a graph server, or an organisation's SQL database? | SQLite, with an embedded graph database possible later as a rebuild from the text. | 16 Oct 2026 |
| Q-06 | How do the authored notes and the graph store stay in step: export and import, or live sync? | Live and one way: the engine watches the notes and updates the store, and every edit is written to the text first. | 16 Oct 2026 |
| Q-07 | Should contested links change query results directly, or only guide the eye? | Guide the eye: results stay the same, contested things are marked, and filtering them out is the user's choice. | 16 Oct 2026 |
| Q-13 | Some original design decisions were not recovered and others survive only as paraphrase: do the requirements resting on them stand? | Review each of the four requirements before slice 7 starts, and until then they stand as written. | 16 Oct 2026 |
| Q-16 | Where are the requirements edited: in a vault, or in this repository? | In this repository: requirements/editor-requirements.md is the one source, changed in a pull request like any file, and no vault holds them. Once graph notes can hold it, the graph moves into one. | 16 Oct 2026 |

---
_Made from `requirements/editor-requirements.md` at [`33c32d0`](https://github.com/rogerbucks/thoughtknot/commit/33c32d05a66e1ae498514070ab88bbb2cc77a8c0) on 2 Nov 2026. This page is generated: change the repository, not this page, as edits here are overwritten._
