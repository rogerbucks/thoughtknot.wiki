# Architecture

ThoughtKnot is built in layers. Each layer only uses the ones below it, so a new app can be added on top without
changing what is underneath.

> This page describes **main**, which the nightly build is made from. The latest release is **[0.9.0](https://github.com/rogerbucks/thoughtknot/releases/tag/0.9.0)**: ✅ is in it, 🌙 is only in the nightly build, 🟡 is being built and ⏳ is planned.

## The layers

The drawing is made from
[`requirements/architecture.gql`](https://github.com/rogerbucks/thoughtknot/blob/main/requirements/architecture.gql), a
graph note kept in the repository. Each box is a part, and each six-sided box is an interface between layers. A dashed
box is planned.

```mermaid
flowchart TB
  subgraph plugins["Plug-ins"]
  end
  subgraph apps["Apps"]
    obsidian["Obsidian plugin<br/><i>:Part</i>"]
    claude_code["Browser editor, from Claude Code<br/><i>:Part</i>"]
    standalone["Standalone app (Tauri)<br/><i>:Part</i>"]
    vscode["VS Code plugin<br/><i>:Part</i>"]
    cowork["Copilot Cowork skill<br/><i>:Part</i>"]
    web_part["The web layer<br/><i>:Part</i>"]
    research_part["The research app, inside Claude<br/><i>:Part</i>"]
  end
  subgraph display["Display layer"]
    display_part["Display layer<br/><i>:Part</i>"]
  end
  subgraph core["Core"]
    core_part["Core<br/><i>:Part</i>"]
    sync_part["Sync between devices<br/><i>:Part</i>"]
    boundary_part["The work and personal boundary<br/><i>:Part</i>"]
    built_in_exports["Built-in data exports<br/><i>:Part</i>"]
  end
  subgraph library["Graph format library"]
    graph_spec_js["Graph format library (JavaScript)<br/><i>:Part</i>"]
    graph_spec_py["Graph format library (Python)<br/><i>:Part</i>"]
  end
  host_interface{{"Host interface (DisplayHost)<br/><i>:Interface</i>"}}
  plugin_interface{{"Plug-in interface<br/><i>:Interface</i>"}}
  storage_interface{{"Storage interface<br/><i>:Interface</i>"}}
  problem_shapes{{"Problems and fixes (Language Server Protocol shapes)<br/><i>:Interface</i>"}}
  plugins -->|uses| display
  apps -->|uses| display
  display -->|uses| core
  core -->|uses| library
  graph_spec_js -.-|offers| problem_shapes
  core_part -.-|offers| plugin_interface
  core_part -.-|offers| storage_interface
  display_part -.-|offers| host_interface
  obsidian -->|implements| host_interface
  claude_code -->|implements| host_interface
  standalone -->|implements| host_interface
  vscode -->|implements| host_interface
  built_in_exports -->|implements| plugin_interface
  classDef planned stroke-dasharray: 5 5,opacity:0.7
```

| Layer | What it does | Parts |
|---|---|---|
| **Plug-ins** | Add exports, theme colours and, later, diagram types, steps, storage and AI providers, through one checked interface. | — |
| **Apps** | Put the editor where people work, each through a small adapter of its own. | [Obsidian plugin](https://github.com/rogerbucks/thoughtknot/blob/main/packages/obsidian/GUIDE.md)<br/>[Browser editor, from Claude Code](https://github.com/rogerbucks/thoughtknot/blob/main/packages/claude-code/GUIDE.md)<br/>[Standalone app (Tauri)](https://github.com/rogerbucks/thoughtknot/blob/main/packages/app/GUIDE.md)<br/>[VS Code plugin](https://github.com/rogerbucks/thoughtknot/blob/main/packages/vscode/GUIDE.md)<br/>[Copilot Cowork skill](https://github.com/rogerbucks/thoughtknot/blob/main/packages/cowork/GUIDE.md)<br/>[The web layer](https://github.com/rogerbucks/thoughtknot/blob/main/packages/web/GUIDE.md)<br/>[The research app, inside Claude](https://github.com/rogerbucks/thoughtknot/blob/main/packages/research/GUIDE.md) |
| **Display layer** | Draws the card, the details and the forms with the web page alone, the same in every app. | [Display layer](https://github.com/rogerbucks/thoughtknot/blob/main/packages/core/GUIDE.md) |
| **Core** | Works out what to draw, the problems and their fixes, and every edit, with no app inside. | [Core](https://github.com/rogerbucks/thoughtknot/blob/main/packages/core/GUIDE.md)<br/>[Sync between devices](https://github.com/rogerbucks/thoughtknot/blob/main/packages/sync/GUIDE.md)<br/>[The work and personal boundary](https://github.com/rogerbucks/thoughtknot/blob/main/packages/boundary/GUIDE.md)<br/>[Built-in data exports](https://github.com/rogerbucks/thoughtknot/blob/main/packages/core/GUIDE.md) |
| **Graph format library** | Reads a graph written in a note and checks it against the rules, in JavaScript and Python. | [Graph format library (JavaScript)](https://github.com/rogerbucks/thoughtknot/blob/main/packages/graph-spec/GUIDE.md)<br/>[Graph format library (Python)](https://github.com/rogerbucks/thoughtknot/blob/main/python/graph_spec/GUIDE.md) |

How notes and boards are shared between devices is drawn in [How sharing works](How-sharing-works). The parts a person can swap are mapped in [Swappable parts](Swappable-parts).

## How the code is structured

Each part is cut into areas. An area is a set of files with one job and the spec section it serves. The graph note
names every area and its files. So a new file has to be placed in one. An area that grows past its ceiling has to be
split, or its ceiling raised on purpose.

An arrow says how many files of one area import the other. Two areas that import each other are listed under the
table: a split would have to untangle them first.

### Display layer (`packages/core/src/display`)

```mermaid
flowchart TB
  display_shell["The display shell<br/><i>:Area</i> · 18 files"]
  display_editor["The text editor<br/><i>:Area</i> · 19 files"]
  display_graph_view["The graph view<br/><i>:Area</i> · 63 files"]
  display_editing["Editing in place<br/><i>:Area</i> · 4 files"]
  display_massive["Huge-graph views<br/><i>:Area</i> · 12 files"]
  display_board["The whiteboard opened<br/><i>:Area</i> · 28 files"]
  display_sketch["Drawing on the graph<br/><i>:Area</i> · 2 files"]
  display_space["The space view<br/><i>:Area</i> · 15 files"]
  display_details["Details and quick info<br/><i>:Area</i> · 12 files"]
  display_levels["Levels of detail<br/><i>:Area</i> · 13 files"]
  display_stage["The new rendering's stage<br/><i>:Area</i> · 17 files"]
  display_untangle["Untangling<br/><i>:Area</i> · 11 files"]
  display_controls["On-screen controls<br/><i>:Area</i> · 10 files"]
  display_rules["Rules on the card<br/><i>:Area</i> · 5 files"]
  display_table["The table<br/><i>:Area</i> · 7 files"]
  display_properties["Property forms<br/><i>:Area</i> · 5 files"]
  display_links["Links panel<br/><i>:Area</i> · 2 files"]
  display_export["Export form<br/><i>:Area</i> · 2 files"]
  display_images["Images<br/><i>:Area</i> · 2 files"]
  display_proposals["Proposal strip<br/><i>:Area</i> · 2 files"]
  display_board -->|2| display_details
  display_board -->|7| display_shell
  display_board -->|3| display_graph_view
  display_board -->|2| display_untangle
  display_editor -->|11| display_shell
  display_editor -->|7| display_graph_view
  display_editor -->|2| display_massive
  display_editor -->|1| display_sketch
  display_export -->|2| display_shell
  display_graph_view -->|37| display_shell
  display_graph_view -->|2| display_images
  display_graph_view -->|12| display_details
  display_levels -->|11| display_graph_view
  display_levels -->|2| display_shell
  display_controls -->|2| display_shell
  display_details -->|13| display_shell
  display_details -->|2| display_properties
  display_details -->|15| display_graph_view
  display_details -->|1| display_controls
  display_details -->|2| display_untangle
  display_details -->|1| display_stage
  display_graph_view -->|1| display_links
  display_graph_view -->|11| display_levels
  display_editing -->|5| display_shell
  display_editing -->|2| display_space
  display_editing -->|9| display_graph_view
  display_editing -->|1| display_table
  display_editing -->|2| display_levels
  display_untangle -->|2| display_controls
  display_untangle -->|2| display_rules
  display_graph_view -->|2| display_editing
  display_graph_view -->|3| display_sketch
  display_graph_view -->|3| display_export
  display_graph_view -->|4| display_rules
  display_graph_view -->|3| display_proposals
  display_graph_view -->|10| display_space
  display_levels -->|1| display_space
  display_levels -->|1| display_details
  display_massive -->|5| display_shell
  display_massive -->|8| display_graph_view
  display_massive -->|1| display_space
  display_massive -->|1| display_details
  display_graph_view -->|18| display_stage
  display_graph_view -->|10| display_controls
  display_details -->|1| display_links
  display_rules -->|3| display_shell
  display_rules -->|4| display_graph_view
  display_graph_view -->|1| display_untangle
  display_sketch -->|3| display_graph_view
  display_sketch -->|1| display_shell
  display_space -->|19| display_graph_view
  display_space -->|2| display_shell
  display_space -->|2| display_details
  display_space -->|2| display_controls
  display_stage -->|6| display_shell
  display_stage -->|3| display_levels
  display_table -->|2| display_graph_view
  display_graph_view -->|2| display_table
  display_untangle -->|3| display_shell
  display_untangle -->|1| display_stage
  display_untangle -->|1| display_graph_view
  display_untangle -->|1| display_levels
  display_graph_view -->|2| display_properties
  display_links -->|1| display_graph_view
  display_links -->|2| display_shell
  display_properties -->|2| display_shell
  display_proposals -->|1| display_graph_view
  display_proposals -->|1| display_shell
```

| Area | What it does | Spec | Files | Lines | Ceiling |
| --- | --- | --- | ---: | ---: | ---: |
| The graph view | The drawing on the card: painting, selection, the view bar and its options, viewport and marks. | §3 | 63 | 10740 | 63 |
| The whiteboard opened | A board opened in a host: panned and zoomed as a drawing, its items dragged, and every edit by keyboard said aloud. | §45 | 28 | 3513 | 40 |
| The text editor | The block editor: typing, completions, drafts, help and the drawing beside the text. | §4 | 19 | 2242 | 40 |
| The display shell | The host interface and its contract, the lifecycle, language, progress, shortcuts and the tour. | §10 | 18 | 1424 | 40 |
| The new rendering's stage | Helpers of the new rendering's stage: dragging an item to a place, the glide, the camera keys, the angle it looks from (flat, tilted or the globe) and the mini-map. | §68 | 17 | 2267 | 40 |
| The space view | The 2.5D and 3D projections: their painters, the switch, the pad and the panel. | §68 | 15 | 2755 | 40 |
| Levels of detail | Big items first, detail on zoom: the clouds that draw each level, their names, the level badge, the cloud card, calm hover and the undo of a move. | §68 | 13 | 1659 | 40 |
| Huge-graph views | The overview, filters, search, growing and laying out of a huge graph on the card. | §53 | 12 | 1106 | 40 |
| Details and quick info | The details panel, sheet and summary of the selected thing, and the quick info shown on hover. | §14 | 12 | 1838 | 40 |
| Untangling | Finding the way round a tangled drawing: the banner, the finder, the legend and exploring from one thing. | §25 | 11 | 1936 | 40 |
| On-screen controls | The docks, chips and sheets that hold a view's controls over the drawing, never shrinking it. | §25 | 10 | 1007 | 40 |
| The table | A graph drawn as a table that works as a data table: its grid, keys, sorting, resizing and look. | §15 | 7 | 830 | 40 |
| Rules on the card | The marks and legend of the style graph's rules, the form that tries or saves a rule, and the intent shown over the drawing. | §56 | 5 | 741 | 40 |
| Property forms | The forms that edit properties and lists, and where a menu is placed. | §14 | 5 | 701 | 40 |
| Editing in place | The editor beside a selected thing: its name, adding, linking and deleting where things are drawn, and how each edit is written and undone. | §72 | 4 | 818 | 40 |
| Drawing on the graph | The Draw tools on the card: the pen, shapes and notes, the layer they draw on, hiding them, and picking one. | §70 | 2 | 425 | 40 |
| Links panel | The list of links and their marks and types. | §18 | 2 | 199 | 40 |
| Export form | The export form and its types. | §16 | 2 | 241 | 40 |
| Images | Image sources and still frames. | §18 | 2 | 74 | 40 |
| Proposal strip | Proposals marked on the drawing and the strip that reviews them. | §17 | 2 | 236 | 40 |

Areas that import each other, which a split would have to untangle:

- Details and quick info ↔ The graph view
- The graph view ↔ Links panel
- The graph view ↔ Levels of detail
- Editing in place ↔ The graph view
- The graph view ↔ Drawing on the graph
- The graph view ↔ Rules on the card
- The graph view ↔ Proposal strip
- The graph view ↔ The space view
- The graph view ↔ Untangling
- The graph view ↔ The table

### Graph format library (JavaScript) (`packages/graph-spec`)

```mermaid
flowchart TB
  lib_entry["The library's entry point<br/><i>:Area</i> · 3 files"]
  lib_reading["Reading a graph<br/><i>:Area</i> · 24 files"]
  lib_rules["The rules<br/><i>:Area</i> · 15 files"]
  lib_joins["Joins and change sets<br/><i>:Area</i> · 13 files"]
  lib_views["Views as text<br/><i>:Area</i> · 2 files"]
  lib_layout["The layout source<br/><i>:Area</i> · 1 files"]
  lib_mesh["The mesh<br/><i>:Area</i> · 6 files"]
  lib_axioms["The axioms<br/><i>:Area</i> · 1 files"]
  lib_clusters["Clusters<br/><i>:Area</i> · 5 files"]
  lib_altitude["Altitude<br/><i>:Area</i> · 2 files"]
  lib_lenses["Lenses<br/><i>:Area</i> · 1 files"]
  lib_calculated["Calculated values<br/><i>:Area</i> · 3 files"]
  lib_process["The process core<br/><i>:Area</i> · 2 files"]
```

| Area | What it does | Spec | Files | Lines | Ceiling |
| --- | --- | --- | ---: | ---: | ---: |
| Reading a graph | Reads a note's graph text into a store and a plain graph, with its values, times and hashes. | §51 | 24 | 3262 | 40 |
| The rules | The spec's rules run on a graph: types, readings, paths, certainty, provenance, judgements and completeness. | §51 | 15 | 1553 | 40 |
| Joins and change sets | Graphs joined by claim with trust and a three-way merge, and change sets checked before they apply. | §51 | 13 | 1998 | 40 |
| The mesh | Graphs joined into one mesh: certainty, time, text merges, same-as links, types and contexts. | §27 | 6 | 661 | 40 |
| Clusters | Clusters and their centroids, cycles, groups for a huge graph, and how tightly each cluster holds. | §31 | 5 | 605 | 40 |
| The library's entry point | The one API every caller requires, the command-line checker and its build. | §51 | 3 | 356 | 40 |
| Calculated values | A schema's calculated properties worked out each time: units, gaps counted, loops named, and a basis for a kept copy. | §57 | 3 | 588 | 40 |
| Views as text | Every view of a graph, and relationships, legends and paths written as Mermaid text. | §7 | 2 | 134 | 40 |
| Altitude | Altitude as a query parameter, audience profiles, and the altitude and topic index. | §32 | 2 | 293 | 40 |
| The process core | The eight kinds every process view reads, transitions and guards, and a run's log with its current states. | §34 | 2 | 314 | 40 |
| The layout source | The Graphviz layout source the core hands to its worker, the same byte for byte as the Python one. | §9 | 1 | 345 | 40 |
| The axioms | The few laws every graph obeys, and the check that finds each one a graph breaks. | §64 | 1 | 153 | 40 |
| Lenses | A lens as graph data: a saved query that answers fresh and is flagged when a schema it uses changes. | §33 | 1 | 163 | 40 |

### The work and personal boundary (`packages/boundary`)

```mermaid
flowchart TB
  boundary_rules["The boundary<br/><i>:Area</i> · 7 files"]
```

| Area | What it does | Spec | Files | Lines | Ceiling |
| --- | --- | --- | ---: | ---: | ---: |
| The boundary | What may cross from the personal layer to a corporate one: a setting, a parcel with no key, the platform's permissions first, and filtered views. | §40 | 7 | 491 | 40 |

### The research app, inside Claude (`packages/research`)

```mermaid
flowchart TB
  research_base["Research app: state, Claude and views<br/><i>:Area</i> · 17 files"]
  research_board["Research app: board, pages and shell<br/><i>:Area</i> · 21 files"]
  research_features["Research app: features and views<br/><i>:Area</i> · 13 files"]
  research_extras["Research app: editing, vocabularies, sync and trust<br/><i>:Area</i> · 28 files"]
  research_tools["Research app: research tools<br/><i>:Area</i> · 5 files"]
```

| Area | What it does | Spec | Files | Lines | Ceiling |
| --- | --- | --- | ---: | ---: | ---: |
| Research app: editing, vocabularies, sync and trust | Ink, the context menu, navigator actions, motion, provenance, vocabularies and ontology, methods, rich editing, desktop, board notes, Obsidian sync, services, picture analysis, translation, derived notes, backup, theses and blind spots, and content first. | §81 | 28 | 3009 | 40 |
| Research app: board, pages and shell | The board, pages and containers, navigation, sharing, export, workspaces, the data model, outputs and the shell that starts the app. | §81 | 21 | 1979 | 40 |
| Research app: state, Claude and views | The store, the calls to Claude, the standard, and the views of a topic: overview, data, research, review, plan, rules. | §81 | 17 | 856 | 40 |
| Research app: features and views | Sources, images, comments, search, to-do anchors, app docs, capture, integrity, board tools and the view types. | §81 | 13 | 1636 | 40 |
| Research app: research tools | The Evidence view and its tools: finding, checking and archiving sources, grades and gaps, extracting elements, standards lookup and the reference manager link. | §81 | 5 | 272 | 40 |

### Core (`packages/core`)

```mermaid
flowchart TB
  core_entry["The entry point<br/><i>:Area</i> · 13 files"]
  core_reading["Reading and drawing a note<br/><i>:Area</i> · 24 files"]
  core_problems["Problems and fixes<br/><i>:Area</i> · 8 files"]
  core_layout["Layout<br/><i>:Area</i> · 40 files"]
  core_editing["Editing the text<br/><i>:Area</i> · 16 files"]
  core_notes["Notes on things<br/><i>:Area</i> · 4 files"]
  core_style["The style graph<br/><i>:Area</i> · 35 files"]
  core_board["The whiteboard<br/><i>:Area</i> · 37 files"]
  core_board_exchange["Whiteboard exchange<br/><i>:Area</i> · 7 files"]
  core_board_first["Beginning on the whiteboard<br/><i>:Area</i> · 1 files"]
  core_board_view["The whiteboard on screen<br/><i>:Area</i> · 1 files"]
  core_sketch["Drawings on the graph<br/><i>:Area</i> · 7 files"]
  core_diagram_types["Diagram types<br/><i>:Area</i> · 6 files"]
  core_views["Views and untangling<br/><i>:Area</i> · 30 files"]
  core_paths["Paths and motion<br/><i>:Area</i> · 6 files"]
  core_properties["Properties and lists<br/><i>:Area</i> · 4 files"]
  core_export["Exports<br/><i>:Area</i> · 19 files"]
  core_proposals["Proposals<br/><i>:Area</i> · 15 files"]
  core_links_images["Links and images<br/><i>:Area</i> · 12 files"]
  core_ai["Sending to an AI<br/><i>:Area</i> · 31 files"]
  core_steps["Steps, sources and import<br/><i>:Area</i> · 12 files"]
  core_settings["Settings<br/><i>:Area</i> · 20 files"]
  core_mesh["The graph mesh<br/><i>:Area</i> · 11 files"]
  core_plugins["Plug-ins<br/><i>:Area</i> · 23 files"]
  core_storage["Storage and changes<br/><i>:Area</i> · 14 files"]
  core_measure["Our own measuring<br/><i>:Area</i> · 7 files"]
  core_routing["Our own link routing<br/><i>:Area</i> · 1 files"]
  core_massive["Huge graphs<br/><i>:Area</i> · 40 files"]
  core_words["Words and languages<br/><i>:Area</i> · 12 files"]
  core_word_catalogues["Word catalogues<br/><i>:Area</i> · 47 files"]
  core_first_run["First run, shortcuts and theme<br/><i>:Area</i> · 3 files"]
  core_permissions["Permissions<br/><i>:Area</i> · 2 files"]
  core_connectors["Connectors<br/><i>:Area</i> · 37 files"]
  core_temporal["Temporal security<br/><i>:Area</i> · 1 files"]
  core_export_code["Export to code<br/><i>:Area</i> · 3 files"]
  core_ai_systems["AI systems<br/><i>:Area</i> · 3 files"]
  core_altitude["Altitude<br/><i>:Area</i> · 4 files"]
  core_process["Process core and views<br/><i>:Area</i> · 3 files"]
  core_drawing_trust["Trust in the drawing<br/><i>:Area</i> · 6 files"]
  core_runs["Runs and the debugger<br/><i>:Area</i> · 4 files"]
  core_profiles["Personal profiles<br/><i>:Area</i> · 5 files"]
  core_discover["Discovery in large graphs<br/><i>:Area</i> · 8 files"]
  core_lenses["Lenses<br/><i>:Area</i> · 2 files"]
  core_vault_lenses["Lenses over the vault<br/><i>:Area</i> · 5 files"]
  core_claude_gate["What Claude may see<br/><i>:Area</i> · 1 files"]
  core_tools["Build and command line<br/><i>:Area</i> · 2 files"]
  core_hosts["Host helpers<br/><i>:Area</i> · 7 files"]
  core_view_types["View types<br/><i>:Area</i> · 30 files"]
  core_render["The rendering rebuild<br/><i>:Area</i> · 27 files"]
  core_tools -->|2| core_reading
  core_tools -->|1| core_layout
  core_drawing_trust -->|1| core_first_run
  core_editing -->|26| core_reading
  core_editing -->|4| core_properties
  core_editing -->|3| core_problems
  core_editing -->|8| core_words
  core_ai -->|25| core_reading
  core_ai -->|19| core_proposals
  core_ai -->|3| core_editing
  core_proposals -->|38| core_reading
  core_proposals -->|1| core_style
  core_proposals -->|17| core_words
  core_reading -->|4| core_problems
  core_reading -->|4| core_style
  core_reading -->|14| core_words
  core_reading -->|3| core_editing
  core_ai -->|26| core_words
  core_ai -->|9| core_settings
  core_ai -->|15| core_style
  core_ai -->|3| core_links_images
  core_ai_systems -->|1| core_permissions
  core_ai -->|11| core_views
  core_ai_systems -->|2| core_proposals
  core_ai -->|2| core_plugins
  core_steps -->|12| core_words
  core_altitude -->|1| core_ai
  core_style -->|8| core_massive
  core_layout -->|10| core_reading
  core_board -->|1| core_permissions
  core_board -->|22| core_words
  core_board -->|6| core_ai
  core_board -->|19| core_reading
  core_board -->|4| core_style
  core_board -->|5| core_proposals
  core_board -->|1| core_board_view
  core_board -->|5| core_layout
  core_board -->|1| core_diagram_types
  core_board_exchange -->|9| core_board
  core_board_exchange -->|1| core_style
  core_board_exchange -->|4| core_words
  core_board -->|1| core_steps
  core_board -->|7| core_editing
  core_board_exchange -->|2| core_reading
  core_board_first -->|3| core_ai
  core_board_first -->|2| core_reading
  core_board_first -->|5| core_board
  core_board_first -->|2| core_board_exchange
  core_board_first -->|2| core_proposals
  core_board_first -->|1| core_editing
  core_board_first -->|1| core_words
  core_board_exchange -->|1| core_entry
  core_board_exchange -->|2| core_connectors
  core_board -->|3| core_entry
  core_board -->|1| core_problems
  core_editing -->|1| core_style
  core_discover -->|4| core_words
  core_massive -->|8| core_words
  core_storage -->|9| core_reading
  core_storage -->|1| core_export
  core_storage -->|1| core_properties
  core_storage -->|3| core_entry
  core_storage -->|4| core_proposals
  core_storage -->|1| core_style
  core_storage -->|8| core_words
  core_words -->|28| core_word_catalogues
  core_claude_gate -->|3| core_ai
  core_claude_gate -->|2| core_words
  core_claude_gate -->|1| core_settings
  core_problems -->|20| core_reading
  core_problems -->|9| core_words
  core_export -->|11| core_words
  core_export -->|3| core_ai
  core_connectors -->|11| core_ai
  core_connectors -->|15| core_steps
  core_connectors -->|9| core_reading
  core_connectors -->|6| core_export
  core_connectors -->|22| core_words
  core_plugins -->|1| core_ai
  core_plugins -->|10| core_words
  core_diagram_types -->|2| core_layout
  core_diagram_types -->|8| core_reading
  core_diagram_types -->|2| core_plugins
  core_diagram_types -->|4| core_style
  core_diagram_types -->|1| core_view_types
  core_diagram_types -->|5| core_words
  core_plugins -->|11| core_storage
  core_connectors -->|1| core_massive
  core_connectors -->|5| core_layout
  core_connectors -->|1| core_claude_gate
  core_steps -->|3| core_export
  core_proposals -->|6| core_properties
  core_proposals -->|7| core_editing
  core_problems -->|3| core_editing
  core_style -->|10| core_diagram_types
  core_style -->|23| core_words
  core_massive -->|27| core_layout
  core_views -->|25| core_reading
  core_views -->|12| core_layout
  core_views -->|23| core_words
  core_views -->|3| core_properties
  core_layout -->|13| core_plugins
  core_layout -->|1| core_routing
  core_words -->|2| core_reading
  core_reading -->|1| core_notes
  core_reading -->|3| core_paths
  core_reading -->|14| core_layout
  core_measure -->|9| core_layout
  core_massive -->|1| core_views
  core_massive -->|15| core_reading
  core_massive -->|6| core_mesh
  core_views -->|3| core_massive
  core_views -->|35| core_style
  core_export_code -->|1| core_proposals
  core_export_code -->|1| core_ai
  core_export_code -->|1| core_words
  core_export -->|1| core_notes
  core_export -->|3| core_layout
  core_export -->|5| core_entry
  core_export -->|13| core_reading
  core_export -->|7| core_style
  core_export -->|3| core_paths
  core_export -->|1| core_first_run
  core_export -->|3| core_links_images
  core_export -->|4| core_settings
  core_export -->|5| core_views
  core_export -->|4| core_sketch
  core_massive -->|2| core_plugins
  core_views -->|1| core_problems
  core_views -->|6| core_editing
  core_massive -->|8| core_style
  core_views -->|1| core_diagram_types
  core_storage -->|1| core_steps
  core_storage -->|1| core_editing
  core_storage -->|4| core_ai
  core_storage -->|1| core_claude_gate
  core_layout -->|3| core_view_types
  core_style -->|25| core_reading
  core_style -->|2| core_properties
  core_hosts -->|1| core_connectors
  core_hosts -->|1| core_ai
  core_hosts -->|2| core_layout
  core_hosts -->|2| core_words
  core_hosts -->|1| core_settings
  core_connectors -->|1| core_problems
  core_links_images -->|7| core_words
  core_links_images -->|1| core_steps
  core_entry -->|9| core_board
  core_entry -->|4| core_view_types
  core_entry -->|1| core_board_first
  core_entry -->|14| core_settings
  core_entry -->|6| core_sketch
  core_entry -->|4| core_board_exchange
  core_entry -->|16| core_connectors
  core_entry -->|6| core_links_images
  core_entry -->|21| core_ai
  core_entry -->|2| core_lenses
  core_entry -->|16| core_style
  core_entry -->|1| core_export_code
  core_entry -->|15| core_export
  core_entry -->|1| core_permissions
  core_entry -->|19| core_views
  core_entry -->|11| core_editing
  core_entry -->|11| core_storage
  core_entry -->|1| core_vault_lenses
  core_mesh -->|1| core_editing
  core_mesh -->|9| core_reading
  core_entry -->|16| core_reading
  core_entry -->|10| core_proposals
  core_plugins -->|12| core_layout
  core_plugins -->|3| core_first_run
  core_plugins -->|5| core_diagram_types
  core_plugins -->|2| core_view_types
  core_plugins -->|5| core_board
  core_mesh -->|3| core_process
  core_mesh -->|4| core_runs
  core_profiles -->|1| core_hosts
  core_entry -->|5| core_paths
  core_entry -->|9| core_steps
  core_entry -->|5| core_plugins
  core_entry -->|5| core_layout
  core_entry -->|5| core_problems
  core_entry -->|6| core_words
  core_entry -->|2| core_first_run
  core_entry -->|3| core_properties
  core_entry -->|2| core_diagram_types
  core_entry -->|1| core_measure
  core_entry -->|3| core_massive
  core_entry -->|1| core_notes
  core_entry -->|1| core_claude_gate
  core_entry -->|2| core_hosts
  core_entry -->|2| core_mesh
  core_entry -->|4| core_altitude
  core_entry -->|1| core_profiles
  core_properties -->|10| core_reading
  core_properties -->|1| core_layout
  core_properties -->|1| core_style
  core_properties -->|1| core_problems
  core_properties -->|2| core_words
  core_properties -->|3| core_editing
  core_sketch -->|11| core_reading
  core_sketch -->|7| core_board
  core_sketch -->|6| core_words
  core_sketch -->|4| core_editing
  core_layout -->|1| core_ai
  core_layout -->|1| core_entry
  core_layout -->|1| core_settings
  core_board_view -->|1| core_diagram_types
  core_board_view -->|1| core_layout
  core_layout -->|16| core_diagram_types
  core_layout -->|1| core_views
  core_layout -->|2| core_words
  core_layout -->|3| core_style
  core_style -->|14| core_layout
  core_lenses -->|1| core_words
  core_problems -->|1| core_ai
  core_paths -->|12| core_reading
  core_paths -->|2| core_layout
  core_paths -->|3| core_style
  core_paths -->|8| core_words
  core_links_images -->|5| core_reading
  core_links_images -->|1| core_editing
  core_properties -->|1| core_notes
  core_links_images -->|1| core_properties
  core_mesh -->|1| core_storage
  core_mesh -->|1| core_temporal
  core_mesh -->|4| core_massive
  core_mesh -->|4| core_ai
  core_mesh -->|1| core_layout
  core_notes -->|8| core_reading
  core_notes -->|1| core_properties
  core_notes -->|2| core_words
  core_reading -->|2| core_properties
  core_reading -->|2| core_links_images
  core_reading -->|2| core_diagram_types
  core_reading -->|3| core_views
  core_notes -->|1| core_editing
  core_steps -->|17| core_reading
  core_massive -->|1| core_entry
  core_editing -->|1| core_layout
  core_editing -->|1| core_export_code
  core_editing -->|1| core_settings
  core_reading -->|3| core_entry
  core_paths -->|2| core_export
  core_paths -->|2| core_entry
  core_paths -->|1| core_notes
  core_paths -->|1| core_problems
  core_paths -->|4| core_editing
  core_links_images -->|1| core_layout
  core_links_images -->|3| core_style
  core_runs -->|1| core_paths
  core_plugins -->|3| core_style
  core_plugins -->|3| core_reading
  core_plugins -->|1| core_claude_gate
  core_plugins -->|3| core_export
  core_plugins -->|2| core_steps
  core_style -->|2| core_plugins
  core_style -->|1| core_view_types
  core_paths -->|1| core_proposals
  core_settings -->|11| core_words
  core_process -->|1| core_runs
  core_proposals -->|1| core_problems
  core_proposals -->|1| core_export
  core_views -->|2| core_entry
  core_export -->|1| core_proposals
  core_export -->|1| core_problems
  core_export -->|1| core_massive
  core_reading -->|2| core_measure
  core_reading -->|1| core_render
  core_render -->|9| core_layout
  core_render -->|5| core_reading
  core_render -->|1| core_routing
  core_render -->|5| core_view_types
  core_render -->|6| core_diagram_types
  core_render -->|2| core_words
  core_render -->|2| core_style
  core_render -->|1| core_entry
  core_render -->|1| core_views
  core_style -->|6| core_editing
  core_discover -->|1| core_lenses
  core_style -->|13| core_views
  core_words -->|2| core_settings
  core_settings -->|1| core_layout
  core_settings -->|2| core_ai
  core_sketch -->|5| core_plugins
  core_sketch -->|4| core_layout
  core_sketch -->|1| core_entry
  core_sketch -->|1| core_massive
  core_sketch -->|1| core_style
  core_sketch -->|2| core_proposals
  core_sketch -->|1| core_steps
  core_steps -->|1| core_layout
  core_massive -->|3| core_diagram_types
  core_steps -->|3| core_views
  core_steps -->|2| core_plugins
  core_steps -->|4| core_proposals
  core_steps -->|1| core_style
  core_massive -->|1| core_ai
  core_massive -->|1| core_properties
  core_settings -->|4| core_reading
  core_settings -->|1| core_editing
  core_style -->|2| core_paths
  core_style -->|2| core_links_images
  core_style -->|1| core_problems
  core_connectors -->|1| core_view_types
  core_temporal -->|1| core_reading
  core_temporal -->|1| core_export
  core_temporal -->|1| core_permissions
  core_connectors -->|2| core_proposals
  core_first_run -->|1| core_entry
  core_mesh -->|4| core_proposals
  core_mesh -->|1| core_entry
  core_mesh -->|1| core_words
  core_diagram_types -->|2| core_properties
  core_views -->|1| core_paths
  core_views -->|1| core_view_types
  core_views -->|1| core_settings
  core_view_types -->|23| core_layout
  core_view_types -->|19| core_plugins
  core_view_types -->|2| core_massive
  core_view_types -->|17| core_diagram_types
  core_view_types -->|3| core_ai
  core_view_types -->|6| core_board
  core_view_types -->|10| core_words
  core_view_types -->|5| core_reading
  core_view_types -->|1| core_editing
  core_view_types -->|2| core_properties
```

| Area | What it does | Spec | Files | Lines | Ceiling |
| --- | --- | --- | ---: | ---: | ---: |
| Word catalogues | Every word the person reads, one catalogue per area of the editor. | §42 | 47 | 5267 | 47 |
| Layout | Hands the drawing to Graphviz in a worker, within its limits, and reads the marks back. | §9 | 40 | 8049 | 41 |
| Huge graphs | A huge graph explored in parts: overview, filters, search, groups, the space view and the drawing store. | §53 | 40 | 6717 | 40 |
| The whiteboard | A whiteboard kept as a board graph in the note: read, written, checked, drawn, said and edited by keyboard. | §45 | 37 | 4609 | 40 |
| Connectors | One graph from many places: each place read by a connector that meets one contract, and the places joined as the mesh joins documents. | §63 | 37 | 4977 | 40 |
| The style graph | The style graph: how a graph is drawn, read, checked, edited and fixed. | §2 | 35 | 5434 | 40 |
| Sending to an AI | The one way anything leaves the editor for an AI model: what may be sent, to which model, and the record kept. | §19 | 31 | 4246 | 40 |
| Views and untangling | Views as queries in the note, what each shows, and the switches that untangle a drawing. | §7 | 30 | 4586 | 40 |
| View types | The view types drawn without Graphviz: arcs, blocks, chords, density, ego, force, grid, hive, matrix, plan, pole, treemap. | §7 | 30 | 3919 | 40 |
| The rendering rebuild | The new rendering, one way down: the scene of a graph, then rooms, detail, marks and the painters (wiki/Rendering-spec.md). | §73 | 27 | 4312 | 40 |
| Reading and drawing a note | Reads a note's graph blocks and works out the boxes, links, colours and zoom to draw. | §3 | 24 | 3705 | 40 |
| Plug-ins | The plug-in interface and its contract, how plug-ins are loaded, called, isolated and served. | §43 | 23 | 2950 | 40 |
| Settings | The editor's options, each with its words, choices and default, and strictness. | §21 | 20 | 2080 | 40 |
| Exports | Exports of the drawing and the data: pictures, pages, frames, CSV, GraphML and more. | §16 | 19 | 2681 | 40 |
| Editing the text | Every edit as text: the pane, writing a block back, names, completions, undo and the things written. | §4 | 16 | 2446 | 40 |
| Proposals | Changes proposed to a graph, by a person or an AI, reviewed and applied one by one. | §17 | 15 | 2311 | 40 |
| Storage and changes | Where notes are kept, the storage contract, and the changes view with its review items. | §41 | 14 | 2223 | 40 |
| The entry point | The core's entry point, what every host imports, and the small helpers shared by all of it. | §10 | 13 | 1077 | 40 |
| Links and images | Links to other notes and images on things, found, checked and kept within limits. | §18 | 12 | 1873 | 40 |
| Steps, sources and import | Graph steps and rules, graph sources in other files, and import from a database. | §20 | 12 | 2245 | 40 |
| Words and languages | How words are read and translated: the word store, its checks, test languages, direction and locale formats. | §42 | 12 | 1177 | 40 |
| The graph mesh | The local store of every note's graph, its rows, its backends and its history. | §27 | 11 | 1483 | 40 |
| Problems and fixes | Finds what is wrong or missing in a graph and offers each fix, in Language Server Protocol shapes. | §8 | 8 | 1179 | 40 |
| Discovery in large graphs | Finding things in a large graph: gap lenses, comparing sets, a working set, bulk edits, a graph as at a day, watching a rule, suggested group names and saved trails. | §60 | 8 | 357 | 40 |
| Whiteboard exchange | A whiteboard read from and written as JSON Canvas, Excalidraw, SVG, PNG and PDF, a PowerPoint deck read into one, and its pictures kept as files. | §45 | 7 | 1088 | 40 |
| Drawings on the graph | Ink, shapes and notes drawn over a graph, kept as a drawings block in the note: read, written, checked, drawn in every view and offered as things and links. The layout block of places, kept apart from the data, is read with the same reader. | §70 | 7 | 1374 | 40 |
| Our own measuring | Reads the DOT the core writes and sizes every box, label and table itself, with no Graphviz. | §53 | 7 | 1123 | 40 |
| Host helpers | Small helpers the hosts share: the matrix table, refusal words, the vault folder, the graphs and things last opened, the notes' earlier versions. | §10 | 7 | 363 | 40 |
| Diagram types | Which diagram type fits a graph, and the table drawn without Graphviz. | §15 | 6 | 838 | 40 |
| Paths and motion | Paths through a graph: edited, played, animated and exported as motion. | §7 | 6 | 1283 | 40 |
| Trust in the drawing | A drawing that follows the engine and holds no state, the accessibility lens, the render cascade and the theme graph. | §36 | 6 | 509 | 40 |
| Personal profiles | A person's own profile shown on their cards alone, what is learned and approved, the pace of a session, and the reminders an outside tool sends. | §39 | 5 | 359 | 40 |
| Lenses over the vault | The Lenses screen's core: an index of every note's facts, a lens run as a list or a board, the Now lens and a lens saved as a note. | §33 | 5 | 441 | 40 |
| Notes on things | The `///` comment lines a thing or link owns, and the note they make. | §24 | 4 | 305 | 40 |
| Properties and lists | Every property of a thing or link, shown inline or in the inspector, lists among them. | §14 | 4 | 913 | 40 |
| Altitude | The altitude and topic index of a note, moving between altitudes, drafts at the bands next to a thing, and a transition that changes depth. | §32 | 4 | 231 | 40 |
| Runs and the debugger | Test runs of a process, stepped and paused, intent checks kept live, saved scenarios and playback. | §35 | 4 | 744 | 40 |
| First run, shortcuts and theme | The first graph from an example, every keyboard shortcut in one list, and the interface's design tokens. | §44 | 3 | 382 | 40 |
| Export to code | Exporting a graph to code: its gap summary, a setting's boundary rules, and secrets held by name only. | §38 | 3 | 429 | 40 |
| AI systems | An outside AI system querying the knowledge under its permissions, and the scoring of the writes it proposes. | §37 | 3 | 470 | 40 |
| Process core and views | One process core under every process view, what each view cannot show, and edits from any view written into the core. | §34 | 3 | 377 | 40 |
| Permissions | Who may read or write a thing through a surface the engine serves, and how a change is previewed and confirmed. | §39 | 2 | 503 | 40 |
| Lenses | The lenses a person can open: the ready-made ones, the saved ones, and how often and how lately each is run. | §33 | 2 | 198 | 40 |
| Build and command line | The build of the layout worker, and the layout source written from the command line. | §9 | 2 | 61 | 40 |
| Beginning on the whiteboard | What a note opens on, the ways to begin an empty board, and a graph built there by typing, by AI or by import. | §76 | 1 | 346 | 40 |
| The whiteboard on screen | The parts of a whiteboard drawn on a screen: its view, tools, bars and lists, and the arrange step that places items. | §45 | 1 | 102 | 40 |
| Our own link routing | Draws the links a person chose right-angled, across and down round the boxes in their way, with no Graphviz. | §25 | 1 | 376 | 40 |
| Temporal security | What time can undo, and the rules that stop it: erasure through history, clocks, replay and expiry checked at use. | §65 | 1 | 280 | 40 |
| What Claude may see | What the browser editor may show Claude, and never a credential. | §26 | 1 | 174 | 40 |

Areas that import each other, which a split would have to untangle:

- Editing the text ↔ Reading and drawing a note
- Editing the text ↔ Properties and lists
- Editing the text ↔ Problems and fixes
- Reading and drawing a note ↔ The style graph
- Reading and drawing a note ↔ Words and languages
- Sending to an AI ↔ Settings
- Sending to an AI ↔ Plug-ins
- Layout ↔ Reading and drawing a note
- Whiteboard exchange ↔ The entry point
- The whiteboard ↔ The entry point
- Editing the text ↔ The style graph
- Problems and fixes ↔ Reading and drawing a note
- Diagram types ↔ Layout
- Diagram types ↔ Reading and drawing a note
- Diagram types ↔ Plug-ins
- Diagram types ↔ The style graph
- Diagram types ↔ View types
- Layout ↔ Plug-ins
- Huge graphs ↔ Views and untangling
- Huge graphs ↔ The graph mesh
- Exports ↔ Paths and motion
- Huge graphs ↔ The style graph
- Layout ↔ View types
- The entry point ↔ Drawings on the graph
- The entry point ↔ Exports
- The entry point ↔ Views and untangling
- The entry point ↔ Storage and changes
- The entry point ↔ Reading and drawing a note
- Plug-ins ↔ View types
- The entry point ↔ Paths and motion
- The entry point ↔ Layout
- The entry point ↔ First run, shortcuts and theme
- The entry point ↔ Huge graphs
- The entry point ↔ The graph mesh
- Properties and lists ↔ Reading and drawing a note
- Properties and lists ↔ The style graph
- Layout ↔ Settings
- Layout ↔ Views and untangling
- Layout ↔ The style graph
- Paths and motion ↔ Reading and drawing a note
- Paths and motion ↔ The style graph
- Links and images ↔ Reading and drawing a note
- Notes on things ↔ Reading and drawing a note
- Notes on things ↔ Properties and lists
- Reading and drawing a note ↔ Views and untangling
- Editing the text ↔ Settings
- Links and images ↔ The style graph
- Plug-ins ↔ The style graph
- Plug-ins ↔ Steps, sources and import
- Settings ↔ Words and languages
- Exports ↔ Proposals
- Reading and drawing a note ↔ The rendering rebuild
- The style graph ↔ Views and untangling

### Sync between devices (`packages/sync`)

```mermaid
flowchart TB
  sync_stack["Sync: the five layers<br/><i>:Area</i> · 28 files"]
```

| Area | What it does | Spec | Files | Lines | Ceiling |
| --- | --- | --- | ---: | ---: | ---: |
| Sync: the five layers | Notes as Automerge text, sealed at rest and on the wire, checked by the engine before they replicate, read by a projection, and one interface for every editor. | §40 | 28 | 2924 | 40 |

### The web layer (`packages/web`)

```mermaid
flowchart TB
  web_site["The web layer<br/><i>:Area</i> · 2 files"]
```

| Area | What it does | Spec | Files | Lines | Ceiling |
| --- | --- | --- | ---: | ---: | ---: |
| The web layer | A read-only site of static files, built from a parcel alone, to host where the owner controls. | §40 | 2 | 90 | 40 |

## The interfaces

Every interface between layers has a contract: a set of checks that any app or plug-in runs against itself. If it
passes, it fits.

| Interface | Where it is defined | Requirements |
|---|---|---|
| [Host interface (DisplayHost)](Adding-a-host) | [`packages/core/src/display/host.ts`](https://github.com/rogerbucks/thoughtknot/blob/main/packages/core/src/display/host.ts)<br/>checks: [`packages/core/src/display/host-contract.ts`](https://github.com/rogerbucks/thoughtknot/blob/main/packages/core/src/display/host-contract.ts) | ✅ `host_contract_published`<br/>✅ `hosts_pass_contract` |
| [Plug-in interface](Writing-a-plug-in) | [`packages/core/src/plugins.ts`](https://github.com/rogerbucks/thoughtknot/blob/main/packages/core/src/plugins.ts)<br/>checks: [`packages/core/src/plugins-contract.ts`](https://github.com/rogerbucks/thoughtknot/blob/main/packages/core/src/plugins-contract.ts) | ✅ `plugin_interface`<br/>✅ `plugin_manifest_limits`<br/>✅ `plugin_contract_suites`<br/>✅ `plugin_theme_tokens` |
| Storage interface | Not written yet | ✅ `storage_contract` |
| [Problems and fixes (Language Server Protocol shapes)](Developer-reference) | [`packages/graph-spec/src/reader/problem-codes.json`](https://github.com/rogerbucks/thoughtknot/blob/main/packages/graph-spec/src/reader/problem-codes.json) | ✅ `lsp_shapes`<br/>✅ `problem_codes` |

## How a note becomes a drawing

```mermaid
flowchart LR
  N["A note<br/><i>:Note</i>"] -->|read by| L["Graph format library<br/><i>:Layer</i>"]
  L -->|graph and problems| C["Core<br/><i>:Layer</i>"]
  C -->|layout source| G["Graphviz, in a worker<br/><i>:Engine</i>"]
  G -->|picture| D["Display layer<br/><i>:Layer</i>"]
  D -->|card, details, forms| A["The app<br/><i>:Host</i>"]
  A -->|an edit| C
  C -->|new text| N
```

1. The **graph format library** reads each `gql` block of the note and checks it against the rules.
2. The **core** works out what to draw, the problems and their fixes. It writes a layout source that is the same, byte
   for byte, in JavaScript and Python.
3. **Graphviz** lays the drawing out in a worker, so the page never freezes.
4. The **display layer** shows the card, the details and the forms, using only the web page.
5. The **app** gives the few things only it knows: icons, notices, menus, its language.
6. An edit goes back through the core, which writes the new text into the note. The note is always the one store.

## The rules between layers

```mermaid
flowchart LR
  s10(["§10 Hosts — one core, Obsidian first, VS Code later<br/><i>:Section</i>"])
  subgraph g_released["✅ Released"]
    host_free_core["host_free_core<br/><i>:Requirement</i>"]
    format_as_library["format_as_library<br/><i>:Requirement</i>"]
    lsp_shapes["lsp_shapes<br/><i>:Requirement</i>"]
    one_colour_map["one_colour_map<br/><i>:Requirement</i>"]
  end
  s10 --- g_released
```

| Requirement | Where it stands | Level | Rule |
|---|---|---|---|
| `host_free_core` | ✅ Released | must | The core must not import obsidian or vscode. |
| `format_as_library` | ✅ Released | must | The reader, the rules, completeness and the layout source must live in their own package, which the plugin uses, and the vault must carry only a generated, read-only copy of each release. |
| `lsp_shapes` | ✅ Released | must | Problems, fixes and suggestions must use the shapes of the Language Server Protocol |
| `one_colour_map` | ✅ Released | should | Theme colours should reach each host through one mapping table. |

## The plug-ins, layers and contracts

```mermaid
flowchart LR
  s43(["§43 Plug-ins, layers and their contracts<br/><i>:Section</i>"])
  subgraph g_released["✅ Released"]
    plugin_interface["plugin_interface<br/><i>:Requirement</i>"]
    plugin_manifest_limits["plugin_manifest_limits<br/><i>:Requirement</i>"]
    plugin_contract_suites["plugin_contract_suites<br/><i>:Requirement</i>"]
    hosts_pass_contract["hosts_pass_contract<br/><i>:Requirement</i>"]
    layers_checked["layers_checked<br/><i>:Requirement</i>"]
    structure_checked["structure_checked<br/><i>:Requirement</i>"]
    affected_tests_by_imports["affected_tests_by_imports<br/><i>:Requirement</i>"]
    plugin_rtl["plugin_rtl<br/><i>:Requirement</i>"]
    plugin_point_versions["plugin_point_versions<br/><i>:Requirement</i>"]
  end
  s43 --- g_released
```

| Requirement | Where it stands | Level | Rule |
|---|---|---|---|
| `plugin_interface` | ✅ Released | must | Diagram types, data exports, graph steps and sources, storage backends, AI providers and the commands and panels a plug-in adds must be reached through one typed, versioned plug-in interface, published with the library, and the built-in ones must register through it too. |
| `plugin_manifest_limits` | ✅ Released | must | A plug-in must declare in a manifest the extension points and host abilities it uses and get nothing else, and a plug-in that throws or runs too long must be stopped and named, never leave a drawing blank. |
| `plugin_contract_suites` | ✅ Released | must | Each extension point must ship a contract suite that any plug-in can run against itself, and every built-in must pass it in CI. |
| `hosts_pass_contract` | ✅ Released | must | Every host's adapter, Obsidian's, the browser page's, the standalone app's and VS Code's, must pass the one shared host contract suite in CI, run against the real adapter. |
| `layers_checked` | ✅ Released | must | Each layer must import only the layers below it, from the graph format library through the core, the display layer and the plug-ins to the hosts, checked in CI on every change. |
| `structure_checked` | ✅ Released | must | The code's structure must be a graph in requirements/architecture.gql: each part cut into areas, each area naming its files, what it does and the spec section it serves. Every shipped file of such a part must be in exactly one area, and an area must hold no more files than its ceiling, 40 unless the graph says otherwise, checked in CI on every change. Two areas that import each other must be recorded in the graph, so a new cycle fails the check until it is untangled or recorded on purpose, and a record of a cycle that is gone fails it too (26 Oct 2026). The wiki's Architecture page must draw the areas and the imports between them from the graph each time it is made (Roger, 24 Oct 2026). |
| `affected_tests_by_imports` | ✅ Released | must | The quick test run must choose, besides the tests named after a changed module, every test that reaches it through the import graph, by importing it directly or through others or by naming it to build, and run the whole suite only for a change no test reaches or one every test shares. |
| `plugin_rtl` | ✅ Released | must | Every plug-in must work in a right-to-left language: what it adds reads in the host's direction, keeps the person's names in their own direction and uses logical sides only, checked by its extension point's contract suite (Roger, 18 Oct 2026). |
| `plugin_point_versions` | ✅ Released | must | The plug-in interface and each extension point must carry a version, major.minor. A host must load a plug-in built for the same major and a minor no higher, and a point that moves on must refuse only the plug-ins that use it, naming that point. |

## Designs

- How ready the layers are for other languages, right-to-left scripts, plug-ins, themes and contract tests:
  [design review](Design-review).
- The whiteboard, a board for brainstorming with several people that decomposes into graph items:
  [whiteboard design](Whiteboard-design).
- Freehand ink, shapes and notes drawn on a graph, pinned to what they mark: [drawings design](Drawings-design).
- Graph notes in Microsoft 365 Copilot Cowork: [Copilot Cowork skill design](Copilot-Cowork-skill-design).
- An AI breaking prose into a graph shown as a proposal: [text to graph design](Text-to-graph-design).
- Claude showing a graph, walking you through it and taking your decision: [Claude presents and decides design](Claude-presents-and-decides-design).
- Who and what each part trusts, where that trust ends, and the gaps found: [trust model](Trust-model).
- Opening, drawing and moving around a graph of 2,000 to 50,000 things in close to real time, measured:
  [massive graphs design](Massive-graphs-design).
- How a graph gets onto the screen: eight layers with one job each, the rules, and the scoreboard that checks them:
  [rendering spec](Rendering-spec).
- Tables and cubes of data a graph names and reads, linked or kept as a snapshot, cached by hash:
  [data tables design](Data-tables-design).
- Clusters a person writes or an algorithm finds, and the centroids that sum them up, on the big-graph groups engine:
  [clusters design](Clusters-design).
- Formatting by rule, intents that things support or contradict, and calculated values with totals:
  [rules, intents and calculated values design](Rules-intents-and-calculated-values-design).
