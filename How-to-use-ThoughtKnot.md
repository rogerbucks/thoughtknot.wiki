# How to use ThoughtKnot

A short guide for everyone, with no technical knowledge needed. The pictures are taken from the latest version each
time it changes, so they show what you will see.

## What it does

You write a few lines in a note that say what things there are and how they are linked. ThoughtKnot turns them into a
drawing right inside the note. You can move around the drawing, change how it is laid out, and edit it, either by typing
or by working with the drawing itself. Needs Obsidian 1.13.0 or newer, on desktop or mobile.

![A graph drawn in a note, with its toolbar above it](images/card.png)

## 1. Write your first graph

In any note, start a block with three backticks and the word `gql`, then list your things and their links:

````text
```gql
// graph: my_first_graph
(question:Question {title: 'Which laptop should I buy?'}),
(light:Option {name: 'The light one'}),
(fast:Option {name: 'The fast one'}),
(light)-[:ANSWERS]->(question),
(fast)-[:ANSWERS]->(question)
```
````

- A **thing** is written in round brackets: a short name, a colon, its kind, and what it says in curly brackets.
- A **link** joins two things with an arrow, and its kind goes in square brackets.
- Switch to reading view, or move your cursor out of the block, and the drawing appears.

You do not need to get it perfect. If something is wrong, ThoughtKnot says what, where, and how to fix it (see step 5).

Rather start from something? Run the command **Insert an example graph**. It adds the block above to the end of your
note, and the drawing appears at once. Or write only the `// graph:` line, and press **Start from an example** on the
empty drawing. A small example is written for you, and a short tour shows what to do next. Skip it whenever you like.
The command **Show the tour** opens it again.

While you type in the editor, ThoughtKnot offers the rest of a word, a kind or a closing bracket after your cursor.
Press Tab to take it, or keep typing to ignore it.

## 2. Move around the drawing

The buttons along the top of each drawing:

| Button | What it does |
|---|---|
| **Fit** | Shows the whole drawing at once |
| **Zoom out** and **Zoom in** | Make the drawing smaller or bigger. You can also pinch, or turn the scroll wheel. Hold Alt or Option to scroll the note instead |
| **Find a thing** | Type part of a name to jump to it |
| **Filter by kind or link** | Show only some kinds of thing or link |
| **View** | Turn helpers on or off, such as labels that appear only when you zoom in |
| **Full screen** | Gives the drawing the whole window |

Tap any thing to see its details and the things linked to it.

The **View** menu offers the same options in every view, flat or in 3D. When a view cannot use one, the option stays
in its place, greyed, with a line saying why. Lenses such as fisheye work in 2D, 2.5D, 3D and on the globe. In 3D,
coming nearer with the camera shows more detail, just as zooming in does on a flat drawing.

![Finding a thing by typing part of its name](images/find.png)

![Showing only some kinds of thing and link](images/filter.png)

### Big things first, detail as you zoom

A big drawing first shows its big groups as soft clouds. Each cloud has its name and how many things are in it. Zoom
in, and the clouds open into smaller groups, then into every thing. The badge in the corner says which level you see,
such as "Level 2 of 4 · Areas".

- **Tap a cloud once** to see what is inside it. **Tap it again** to fly in. **Back** in the badge goes out again.
- **Point at a cloud** and its highlight shows as soon as your pointer stops.
- **Roads** between clouds show the links between groups. A signpost at each end says where the road goes.
- **The colour chips** under the badge pick a colour for each subject. Point at a chip to bring that subject forward.
- **The mini-map** shows every subject as a patch of its colour, so you always know where you are.
- **✎ beside a subject**, or a right-click on a cloud, opens its card. Rename the group there, merge it into another,
  or choose **Not a group** to take it apart.
- **Undo** shows for a few seconds after you move a thing or change a group. Ctrl+Z (Cmd+Z on a Mac) does the same.

With AI on, **Name with AI** asks your AI to name the subjects, areas and topics. The names are saved in your note.

## 3. Change the layout

Press **Diagram type** (just above the drawing) to choose how it is laid out. It can be a network, a tree, a flow, a
circle around one thing, lanes, a timeline, or a table. ThoughtKnot suggests the type that suits your graph best, and explains why a
type cannot be used when it does not fit.

![The side rail: 2D, 2.5D, 3D and the globe, then the list of link types, each with its picture](images/diagram-types.png)

## 4. Edit the graph

There are two ways to edit:

- **Edit here** opens the text right under the drawing. Type, and the drawing updates as you go. Press **Done** when
  you are finished. **Lock the graph** stops anyone changing it by accident.
- **Edit in pane** opens the graph beside your note, so you can see both at once.

You can also add things with **Add a thing**, and every change can be undone.

![Editing the graph in place, below its drawing](images/edit-here.png)

## 5. Fix problems

Sometimes something in a graph is not right, such as a link to a thing that does not exist. Then the button at the top
left of the drawing shows how many problems there are, instead of "No problems". Press it to see each one, with the line it is on
and the fix. The drawing still shows your best guess, marked with a warning sign and a dashed line, so you never lose
your work.

![The graph open in a pane beside the note, showing a problem and how to fix it](images/edit-in-pane.png)

## 6. Share a picture

Press **Export** to save the drawing as an image. Choose what to export (for example the whole drawing), the format and a
light or dark theme, then press **Export it**.

![The export form: what to export, the format and the theme](images/export.png)

## 7. Ask questions of a graph

A block that starts with `MATCH` asks a question of a graph instead of drawing one. For example: "which option has the
most reasons in its favour". It is shown as text. Press **Copy** to copy it, or **Edit** to change it.

## 8. Use AI, safely

ThoughtKnot can ask an AI model to suggest changes to a graph. It is **off until you turn it on**, and even then:

- nothing is sent until you press Send, and you see exactly what will be sent first;
- you choose which AI models it may use, and how sensitive a note each one may see;
- the AI only ever suggests: you accept or reject each change yourself.

To start, turn on **Use AI models** in the settings, add a model, then run the command **Ask an AI model to propose
changes**. The full details are in the
[privacy section of the README](https://github.com/rogerbucks/thoughtknot#privacy-and-network-use).

## Tips

- **Lost some typing?** Run the command **Recover kept drafts into a new note**. ThoughtKnot keeps a draft of every edit
  until it is saved into the note.
- **Sharing a note with other tools?** The command **Convert this note to standard GQL** rewrites the shortcuts Graph
  Note allows into the standard form other tools read.
- **Printing a note?** Each graph is printed whole, in light colours, with its legend. The buttons are left out.
- **On a phone,** tap where you would click, and pinch to zoom. Everything works offline.
- **Using only a keyboard?** Every button can be reached with Tab, and Escape closes whatever is open. Press ? on a
  drawing to see every keyboard shortcut. In Obsidian, give the drawing's commands keys of your own in Settings, Hotkeys.

## Settings

Find these in Obsidian under Settings, then Community plugins, then ThoughtKnot. This list is made from the plugin
itself, so it is always complete.

### Language

| Setting | What it does | Choices |
|---|---|---|
| **Language** | The language the editor speaks: the same as the app it runs in, or one chosen here. | Same as the app, English (UK) |

### Strictness

| Setting | What it does | Choices |
|---|---|---|
| **Strictness** | How strictly a graph is read against standard GQL. | Standard, Forgiving, Simplified |
| **Allowed in Simplified** | The ways Simplified lets a graph leave standard GQL as written. An engine or an export still gets standard GQL. | A missing comma, A comma with nothing after it, A link type without its colon |

### AI models

| Setting | What it does | Choices |
|---|---|---|
| **Use AI models** | Whether the editor may send anything to an AI model. Even when on, nothing is sent until you send it. It goes only to a model set up below, once you have seen exactly what it will send. | Off: nothing is ever sent, On: send only when I say |
| **Classifications** | The classifications a note may carry, lowest first, one per line. | — |
| **Unlabelled notes count as** | The classification a note with no classification counts as when it would be sent to an AI model. The most sensitive until you choose: nothing at it is ever sent, so an unlabelled note goes to no model. | — |
| **Unlabelled repository files count as** | The classification a file of a note’s repository with no classification counts as, when you review its change with Claude. The lowest until you choose a stricter one. | — |
| **AI models** | Each AI model the editor may ask, and its purpose. Each has a ceiling: the highest classification of note it may be sent, or a row of the destination matrix. | — |
| **Destination matrix note** | The note that holds the vault’s destination matrix, by its path. A model can then take a row of it in place of a ceiling. | — |
| **Matrix classes** | Classes of the matrix that go by another name than a classification, one per line as matrix name: classification. A class matched by neither is flagged and never sent. | — |
| **Public reviewers in this vault** | What a cloud model may be sent from this vault. Off until you choose. You see what one of your notes would send first, and you can turn it off at any time. | Off: private reviewers only, Names, kinds and links only, Note text as well |
| **Describe pictures with AI** | A picture with no title and caption of its own gets a proposed title, what is seen in it and the topics it fits. A private reviewer only, unless you choose a public one. You keep or drop what it proposes. | Private reviewer only, Off: never describe pictures, A public reviewer too: it is sent the picture |
| **Time box for AI** | How long AI may work each day, from the first time you send. After it, AI waits until tomorrow. Off until you set it. | Off: no limit, 15 minutes a day, 30 minutes a day, An hour a day, Two hours a day |
| **Quiet hours for AI** | Hours when AI never works, in this device’s time. Off until you set them. | Off: none, 9 pm to 7 am, 10 pm to 7 am, 11 pm to 6 am, 8 pm to 8 am |

### Formatting

| Setting | What it does | Choices |
|---|---|---|
| **Indent** | How the editor indents the later lines of a thing it writes. | Two spaces, Four spaces, A tab |
| **Redraw while typing** | When the drawing changes as you type a graph. Either way it keeps its zoom, and the boxes you did not change stay where they were. | After each pause in typing, When I press Done or leave the text |

### Drawing

| Setting | What it does | Choices |
|---|---|---|
| **Notes open on** | What a note opens on: its whiteboard, or its graph drawn first. A note you turned to its graph stays so. | The whiteboard, The graph |
| **View preset** | A way of seeing graphs, named by what it helps with. It sets the Drawing settings below, each still yours to change. | Default, Focus support, Calm and predictable, Detail first, Big picture first, Reading support, Your own |
| **Your own view preset** | Paste the text of a view preset file to use it as Your own. It is checked first. Export writes the preset in use, as you have set it, to a file. | — |
| **Direction** | Which way a drawing runs: the best fit, or always one of the directions the locked style allows. | Best fit, Left to right, Top to bottom |
| **Focus reaches** | How far focus reaches from a selected thing: its own links, or those of the things at their other ends too. | One step, Two steps |
| **Hide labels too small to read** | Whether a link’s label shows only when zoomed in far enough to read it; a graph’s View menu can change it. | On, Off |
| **Fold busy things** | Whether a thing with many links draws them folded into one stub marked with their count; a graph’s View menu can change it. | On, Off |
| **Fold groups** | Whether each group draws as one box showing how many things it holds; a graph’s View menu can change it. | On, Off |
| **Bundle links between groups** | Whether links running between the same two groups share one trunk; a graph’s View menu can change it. | On, Off |
| **Lanes by kind** | Whether kinds that link in order each get a lane, or a plane in space; a graph’s View menu can change it. | On, Off |
| **Draw notes as callouts** | Whether each note written above a thing or link is drawn on the drawing as a callout, joined to its thing by a dashed line. Off unless you turn it on; a note always shows in its thing’s details. | On, Off |
| **New rendering** | Draws graphs that have subjects and areas with the new rendering: clouds, roads and names, one level per scroll step. On unless you turn it off; off draws them as before. | Off, On |
| **Mini-map** | A small copy of the whole drawing with the part in view outlined; tap or drag it to move the view. Shown never, only when the drawing is bigger than its view, or always. | Off, When the drawing does not fit, Always |
| **Keep the details open** | Whether the details panel stays open beside the drawing, or below it where the card is narrow. While nothing is chosen, it shows a summary of the graph. Off unless you turn it on. | On, Off |
| **Tallest drawing in a note** | How much of the window a drawing in a note may take. A taller one is fitted inside, so the rest of the note stays in reach. | Half the window, Three quarters of the window, No limit |
| **Easier reading** | Spreads out the text of the bar and the panels: a taller line, wider letters and wider words. It helps readers who find dense text tiring. Off unless you turn it on. | On, Off |
| **Your own view presets** | The view presets you saved, each with the name you gave it. Pick, rename or delete them here. | — |

### Export

| Setting | What it does | Choices |
|---|---|---|
| **Export theme** | The colours an exported image is drawn in, fixed so it reads the same outside Obsidian. | Light, Dark |
| **Companion note** | Whether an export saved into the vault also gets a short note linking the image to its source. | No companion note, Write a companion note |
| **Export folder** | The vault folder exports are saved in; left empty, an export is saved next to its note. | — |
| **Ask before exporting above** | Exports of a note above this classification ask you first. Choose one of the classifications set above. | — |
| **Pictures for readers without ThoughtKnot** | Notes in these folders get a picture after each graph, so GitHub and other Markdown apps show it. Part folders with commas; write / for the whole vault. Left empty, a note gets pictures only once you turn them on for it. | — |
| **Picture folder** | The vault folder the pictures are kept in. Left empty, they go where Obsidian keeps new attachments. | — |

### Proposals

| Setting | What it does | Choices |
|---|---|---|
| **Your name on decisions** | The name recorded when you accept or reject a change in a proposal. It is kept exactly as you type it. Left empty, it is recorded as “you”. | — |
