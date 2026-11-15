# Developer reference

> This page describes **main**, which the nightly build is made from. The latest release is **[0.9.0](https://github.com/rogerbucks/thoughtknot/releases/tag/0.9.0)**: ✅ is in it, 🌙 is only in the nightly build, 🟡 is being built and ⏳ is planned.

The numbers and lists a plug-in, a host or a tool that reads graph notes is built against.

## Versions

| Interface | Version | Changes when |
|---|---|---|
| Plug-in interface (`PLUGIN_API`) | `1.2` | A plug-in built for another version is refused. |
| Host interface (`HOST_CONTRACT_VERSION`) | `7` | Every change to `DisplayHost`. |

## Problem codes

Every problem the reader raises has a stable code, the same in JavaScript and Python, and given as the Language Server Protocol diagnostic code. A code is never reused. Each `{name}` is filled in by the problem.

| Code | Problem | Fix | Spec | Raised by |
|---|---|---|---|---|
| `GN101` | the block names no graph | start it with '// graph: &lt;name>' | §3 | JavaScript, Python |
| `GN102` | the graph name '{name}' is not one word | use letters, digits and underscores only, such as reader_choice, not reader-choice | §3 | JavaScript, Python |
| `GN103` | a comment must be on a line of its own: // also occurs inside values, such as ni:/// hashes | put the comment on its own line | §3 | JavaScript, Python |
| `GN104` | cannot read '{text}' | a data block holds only things, links and plain values | — | JavaScript, Python |
| `GN105` | '{escape}' is not an escape GQL names | double the backslash to write a backslash: \\{escape} | — | JavaScript, Python |
| `GN106` | the block is written in format {version}, newer than this reader, which reads format {reads} | read it with a newer reader: its text is kept as written | §3 | JavaScript, Python |
| `GN107` | the block is written to Graph Spec {version}, newer than this reader, which implements Graph Spec {reads} | upgrade ThoughtKnot to read it: its text is kept as written | §3 | JavaScript, Python |
| `GN201` | expected '{expected}', found '{found}' | write '{expected}' here | §3 | JavaScript, Python |
| `GN202` | expected a name, found '{found}' | write a name here, in letters, digits and underscores | §3 | JavaScript, Python |
| `GN203` | '{text}' is not a date | write DATE 'YYYY-MM-DD' | — | JavaScript, Python |
| `GN204` | '{text}' is not an instant | write DATETIME 'YYYY-MM-DDTHH:MM:SS+HH:MM' | — | JavaScript, Python |
| `GN205` | '{text}' has no offset | add its offset from UTC, such as +10:00 | §9 | JavaScript, Python |
| `GN206` | '{text}' is not an instant: in UTC it falls outside years 1 to 9999 | write DATETIME 'YYYY-MM-DDTHH:MM:SS+HH:MM' within years 1 to 9999 | — | JavaScript, Python |
| `GN207` | '{token}' is not a value a graph can hold | use 'text', a number, TRUE, FALSE, DATE '…' or DATETIME '…' — no lists, no expressions | — | JavaScript, Python |
| `GN208` | id {written} is not text | write id: {quoted} — a thing's id is always text | §3 | JavaScript, Python |
| `GN209` | SET would change {var}'s id, and a thing's id never changes | write the right thing, then link {var} to it or supersede it | §3 | JavaScript, Python |
| `GN210` | unexpected '{token}' | a data block ends after its INSERT and SET | §3 | JavaScript, Python |
| `GN211` | '{text}' is too big to hold exactly | write it as text, in quotes | §9 | JavaScript, Python |
| `GN301` | [{written}] has no colon, and graph {graph} has no relationship type called {written} | a relationship type is written with its colon: [:{type}] | — | JavaScript, Python |
| `GN302` | [{written}] has no colon, and graph {graph} has relationship types {types} and {last}, which differ only by case | write the one meant with its colon, such as [:{type}] | — | JavaScript, Python |
| `GN303` | this is a query block | queries ask questions of a graph; they are not data | — | JavaScript, Python |
| `GN304` | this is an excerpt | an excerpt illustrates part of a graph; it is not data | — | JavaScript, Python |
| `GN305` | MATCH must find a thing by its id alone | write MATCH (v:Label {id: '…'}) | — | JavaScript, Python |
| `GN306` | MATCH finds no {labels} with id '{id}' in graph {graph} | the thing must be written earlier — in this document or one loaded before it | — | JavaScript, Python |
| `GN307` | {var} is written twice | give each new thing its own variable | — | JavaScript, Python |
| `GN308` | id '{id}' is already a thing in graph {graph} | an id names one thing — MATCH it to add to it, or supersede it | §10 | JavaScript, Python |
| `GN309` | {var} is used before it is written | write the thing before any link that uses it | §3 | JavaScript, Python |
| `GN310` | no thing called {var} in graph {graph} | check the spelling — or write it here with its kind: ({var}:Kind {…}) | — | JavaScript, Python |
| `GN311` | SET names {var}, which is no thing in graph {graph} | check the spelling — SET names a thing by its id | — | JavaScript, Python |
| `GN401` | a target is named by its id alone | write MATCH (v:Kind {id: '…'}) — a thing by its name, a link by its two ends and its type | — | JavaScript, Python |
| `GN402` | a link is named by its type | write [r:TYPE] — a link by its two ends and its type | — | JavaScript, Python |
| `GN403` | a link is named by its two ends and its type alone | leave its values to a SET | — | JavaScript, Python |
| `GN404` | this names more than one target | a DELETE or SET names exactly one target | §24 | JavaScript, Python |
| `GN405` | {var} is not the one target | a DELETE or SET names exactly one target | §24 | JavaScript, Python |
| `GN406` | a DELETE needs the target it removes | write MATCH (v:Kind {id: '…'}) DELETE v | — | JavaScript, Python |
| `GN407` | DETACH is followed by DELETE | write DETACH DELETE v | — | JavaScript, Python |
| `GN408` | this removes more than one target | a DELETE or SET names exactly one target | §24 | JavaScript, Python |
| `GN409` | unexpected '{token}' | a DELETE ends after the one target it removes | — | JavaScript, Python |
| `GN410` | a link has no links to detach | write DELETE r | — | JavaScript, Python |
| `GN411` | a change is a DELETE or a SET | write DELETE or SET after the MATCH | — | JavaScript, Python |
| `GN412` | this changes more than one target | a DELETE or SET names exactly one target | §24 | JavaScript, Python |
| `GN413` | SET would change {var}'s id, and a thing's id never changes | write the right thing, then supersede it | §3 | JavaScript, Python |
| `GN414` | {key} is not a name a SET may give a value to | choose another name for the value | — | JavaScript, Python |
| `GN415` | unexpected '{token}' | a SET ends after its values | — | JavaScript, Python |
| `GN416` | the block names graph {named}, but the base gives it as graph {graph} | give it as graph {named} — a block is loaded into the graph its first line names | §3 | Python |
| `GN501` | id '{id}' is already a thing | an id names one thing — MATCH it to add to it, or supersede it | §10 | Python |
| `GN502` | cannot find where {var} is written | write it as (name:Kind {…}) | — | Python |
| `GN503` | [{written}] has no colon | an engine is given only corrected text — read the block with its graph and load Store.corrected(block), or write it with its colon: [:{type}] | — | Python |
| `GN601` | the block is {size} characters long, over the limit of {limit} | split it into smaller graphs, each in its own block | — | JavaScript, Python |
| `GN602` | graph {graph} holds more than {limit} things and links | split it into smaller graphs that link to each other | — | JavaScript, Python |
| `GN603` | paths open into paths more than {limit} deep | give the paths fewer levels, at most {limit} | — | JavaScript, Python |
| `GN604` | a join of {count} documents is over the limit of {limit} | join at most {limit} documents at a time, then join the results | — | JavaScript, Python |
| `GN605` | the documents joined hold more than {limit} things and links | join fewer or smaller documents at a time | — | JavaScript, Python |

## Standard schemas

A graph can name one in its first line, such as `// graph: reader · schema decision@1`, and needs no schema of its own.

| Schema | What it is for |
|---|---|
| `decision@1` | The standard schema for a decision: a question, the options that answer it, and the reasons for and against each. |
| `intent@1` | The standard schema for an intent: what a person is trying to reach, and the things that support or contradict it. |

---
_Made from `packages/graph-spec/src/reader/problem-codes.json`, the core and its contracts at [`83da6cd`](https://github.com/rogerbucks/thoughtknot/commit/83da6cdfb46610a9caf8015cdb97ba9007bf4665) on 15 Nov 2026. This page is generated: change the repository, not this page, as edits here are overwritten._
