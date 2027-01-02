# std/components

The records that the components in `std/components` take, and the folder itself.

A component of the folder is headless: it writes the elements, the names and the
states assistive technology reads, and only the styles its behaviour needs. A class
on its tag styles its root. Each one works from the server's HTML alone;
`web/vyrn-ui.js` adds arrow keys, copying and the current section if a page loads
it.

```vyrn
import { components } from "std/vyx"
import { home } from components("./components", "std/components")
```

## Tab

`type`, at line 17.

```vyrn
type Tab = { export id: String, export label: String }
```

One tab: its label, and the `id` of the `<TabPane>` it shows.

## NavLink

`type`, at line 20.

```vyrn
type NavLink = { export label: String, export href: String }
```

A named link.

## NavNode

`type`, at line 25.

```vyrn
type NavNode = {
    export label: String,
    export icon: Option<Markup>,
    export href: String,
    export current: Bool,
    export open: Bool,
    export children: Array<NavNode>,
}
```

A row of a navigation tree. A row with `children` is a section, `open` from the
start or not; `current` marks the page being read. `icon` stands before the label,
hidden from assistive technology.

## Choice

`type`, at line 35.

```vyrn
type Choice = { export value: String, export label: String }
```

One of a set of values a reader picks from.

## ChoiceGroup

`type`, at line 38.

```vyrn
type ChoiceGroup = { export label: String, export choices: Array<Choice> }
```

Choices under a heading. If `label` is "", there is no heading.

## oneGroup

`fn`, at line 41.

```vyrn
fn oneGroup(choices: consume Array<Choice>) -> Array<ChoiceGroup>
```

`choices` as one group without a heading.

## looseChoices

`fn`, at line 46.

```vyrn
fn looseChoices(groups: Array<ChoiceGroup>) -> Array<Choice>
```

The choices of the groups in `groups` that have no heading.

## headedGroups

`fn`, at line 59.

```vyrn
fn headedGroups(groups: Array<ChoiceGroup>) -> Array<ChoiceGroup>
```

The groups in `groups` that have a heading.

## chosenLabels

`fn`, at line 71.

```vyrn
fn chosenLabels(groups: Array<ChoiceGroup>, values: Array<String>, none: String) -> String
```

The labels of the choices whose value is in `values`, in the order they are listed, or
`none` if there is no such choice.

## choiceInput

`fn`, at line 85.

```vyrn
fn choiceInput(several: Bool) -> String
```

The input type of a choice: a checkbox if the reader may pick `several`, otherwise a
radio button.

## DateText

`type`, at line 90.

```vyrn
type DateText = String where value =~ "|[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])"
```

A date as `YYYY-MM-DD`, or "" for none.

## CheckNode

`type`, at line 94.

```vyrn
type CheckNode = {
    export value: String,
    export label: String,
    export open: Bool,
    export children: Array<CheckNode>,
}
```

A row of a `<CheckTree>`. One with `children` is a group, `open` from the start or not,
whose own `value` tells it from the other rows and is not sent.

## Share

`type`, at line 102.

```vyrn
type Share = String where value =~ "1/4|1/3|1/2|2/3|3/4"
```

The share of a `<Splitter>` that its first pane has at the start.

## percentOf

`fn`, at line 105.

```vyrn
fn percentOf(share: Share) -> Int64
```

`share` in percent, rounded.

## barOrientation

`fn`, at line 117.

```vyrn
fn barOrientation(stacked: Bool) -> String
```

The `aria-orientation` of the bar between two panes: that of the bar, which crosses the
direction the panes stand in.

## Tag

`type`, at line 122.

```vyrn
type Tag = String where value =~ "[^,]+"
```

One text of a `<TagsInput>`. A comma separates them, so a tag cannot contain one.

## tagText

`fn`, at line 125.

```vyrn
fn tagText(tags: Array<Tag>) -> String
```

`tags` as the text a `<TagsInput>` holds and a form sends.

## tagsOf

`fn`, at line 134.

```vyrn
fn tagsOf(text: String) -> Array<Tag>
```

The tags in `text`, which a form sent for a `<TagsInput>`, each once and in order.

## Shortcut

`type`, at line 148.

```vyrn
type Shortcut = String
    where value =~ "|(Control|Alt|Meta)\\+(Shift\\+)?[A-Z0-9]( (Control|Alt|Meta)\\+(Shift\\+)?[A-Z0-9])*"
```

Keys that press a button from anywhere on the page, or "" for none, with a space between
two choices. One of `Control`, `Alt` and `Meta` is part of each, since a letter alone is
what a reader types and what speech input sends.

## ToastSeconds

`type`, at line 152.

```vyrn
type ToastSeconds = Int64 where value == 0 || value >= 5
```

How long a `<Toast>` stays, in seconds: long enough to read, or 0 for until it is closed.

## dayList

`fn`, at line 155.

```vyrn
fn dayList(days: Array<DateText>) -> String
```

`days` as one text, a space between two.

## optionRows

`fn`, at line 164.

```vyrn
fn optionRows<T>(value: consume Option<T>) -> Array<T>
```

`value` as a list of at most one row, which a template loops over.

## given

`fn`, at line 172.

```vyrn
fn given(text: String) -> Option<String>
```

`text`, or nothing when it is empty, for an attribute that an unset prop leaves out.

## currentPage

`fn`, at line 177.

```vyrn
fn currentPage(here: Bool) -> Option<String>
```

The value of `aria-current` on a link that names the page being read when `here`.

## tabSelected

`fn`, at line 182.

```vyrn
fn tabSelected(tabs: Array<Tab>, id: String) -> String
```

The value of `aria-selected` on the tab `id` of `tabs`, whose first is shown first.

---

From https://vyrn-lang.github.io/docs/std/components.html — generated by `site/export.vyrn` from the Vyrn repository.
