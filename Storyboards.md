# Storyboards

A storyboard is a step-by-step animation. It shows cards and arrows, and it reveals them one step at a time with a caption for each step. Use a storyboard when you want to walk your reader through a process, rather than show a fixed diagram.

FlowMotion detects a storyboard by its top-level `scenes:` key. A storyboard is written in YAML or JSON, in a `flowmotion` block or in a `.flow` file.

## Parts of a storyboard

| Part | What it is |
| --- | --- |
| `title` | The title of the storyboard. Optional. |
| `speed` | The default length of each step, in milliseconds. The range is 300 to 20000. The default is 2200. |
| `elements` | The cards, groups, and arrows. Up to 300 elements. |
| `scenes` | The chapters of the story. Each scene has a `label` and a list of `beats`. |

## Elements

Each element has an `id`. Refer to the `id` in the beats.

### Cards

A card is a box with a title and an optional subtitle.

```yaml
- id: customer
  type: rectangle
  content:
    - { type: title, text: Customer }
    - { type: subtitle, text: Places an order }
  width: 180
```

- `type: rectangle` draws a card. `type: cylinder` draws a card in the shape of a database.
- `width` sets the width of the card. `minCardHeight` sets the minimum height.

### Groups

A group places other elements inside a labelled box.

```yaml
- id: checkout
  type: group
  label: { title: Checkout }
  children: [customer, shop]
  layout: { direction: row, gap: 24, align: center }
```

- `children` lists the element `id`s inside the group.
- `layout.direction` is `column` (the default) or `row`.
- `layout.gap` sets the space between children. The default is 12.
- `layout.align` is `stretch` (the default), `center`, or `start`.

### Arrows

An arrow connects two elements.

```yaml
- id: order
  type: arrow
  start: { id: customer }
  end: { id: shop }
  label: { text: POST /orders }
```

- `start` and `end` name the elements the arrow joins.
- `label.text` sets the text on the arrow.
- `quiet: true` draws the arrow faintly, so that it does not compete for attention.

## Scenes and beats

A scene is a chapter. A beat is one step inside a scene. FlowMotion shows the beats in order.

```yaml
scenes:
  - label: Step 1
    beats:
      - say: The customer places an order.
        edges: order
        show:
          customer:
            - { tag: cart, tone: blue, text: "2 items" }
      - say: The API accepts it.
        light: [shop]
        show:
          shop:
            - { tag: status, tone: green, text: Accepted, mark: new }
```

Each beat can use these keys:

| Key | What it does |
| --- | --- |
| `say` | The caption shown for the beat. |
| `ms` | The length of this beat, in milliseconds (200 to 60000). It overrides `speed`. |
| `edges` | The arrows to animate in this beat. Give one `id`, or a list of `id`s. |
| `show` | The rows to reveal inside a card. The key is the card's `id`. |
| `light` | The elements to highlight in this beat. |

### Rows inside a card

Each row in `show` can use these keys:

- `tag`: a small label on the left.
- `text`: the main text.
- `meta`: a secondary line.
- `mark`: a marker on the right, for example `new`.
- `tone`: the colour of the row. The options are `gray` (the default), `blue`, `purple`, `green`, and `orange`.
- `mono`: shows the text in a fixed-width font, for code or identifiers.

A row can also be a small graph. Set `type: graph`, then use `nodes` (the names), `links` (pairs of names, such as `[a, b]`), and `lit` (the nodes to highlight).

### Arrows in more detail

In `edges`, you can write an object instead of an `id`:

- `edge`: the arrow's `id`.
- `data`: a short text that travels along the arrow during this beat.
- `back`: `true` to animate the arrow in the reverse direction, from its end to its start.

## Showing a storyboard in a note

Use a `src:` block, the same as for any other diagram file. Storyboards can also use the `header` and `footer` options:

````markdown
```flowmotion
src: ./order-story.flow
header: true
footer: true
height: 70vh
```
````

- `header: true` shows the scene label above the diagram.
- `footer: true` shows the caption (`say`) of the current beat below the diagram.

## Playback

Storyboards use the same playback controls as other diagrams. Click the diagram to pause or play it. The **Speed** setting and the step buttons work in the same way. See [Playback and timing](Playback-and-Timing).

## Notes

- The `caption` key in a scene is accepted, but it is not shown. Use `say` in each beat.
- The `route` key on an element is accepted, but it is ignored.

## Related pages

- [Reusing diagrams](Reusing-Diagrams) for the `header` and `footer` options.
- [Known limitations](Known-Limitations).
