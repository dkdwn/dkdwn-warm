# Dkdwn Warm

A warm, low-glare theme for [Zed](https://zed.dev). Brown-black backgrounds, cream text and a handful of muted earthy accents, tuned for long reading sessions rather than for screenshots.

It ships in two variants: **Dkdwn Warm** (dark) and **Dkdwn Warm Light**.

<p align="center">
  <img src="assets/preview-dark.svg" alt="Rust code with foo and bar in Dkdwn Warm, dark variant" width="640">
</p>

## The idea

- **No pure black, no pure white.** The darkest surface is `#17130f`, a roasted brown. The light variant sits on a paper tone, `#f7f1e8`.
- **One hot color.** Ember orange (`#e3a06e`) carries keywords, the cursor, focus borders and active tabs. Everything else stays calm.
- **Text before decoration.** Punctuation and operators are pushed back to a muted tan so identifiers and strings stand out.
- **Low contrast chrome.** Borders, indent guides and wrap guides are barely one step off the background. You see them when you look for them.
- **Italics only where they mean something:** comments, `self`, and link URLs.

## Variants

### Dark

<img src="assets/palette-dark.svg" alt="Dkdwn Warm dark palette" width="620">

### Light

<img src="assets/preview-light.svg" alt="Rust code with foo and bar in Dkdwn Warm Light" width="640">

<img src="assets/palette-light.svg" alt="Dkdwn Warm light palette" width="620">

The light variant keeps the same roles as the dark one, with every accent darkened enough to read on paper.

## Syntax, token by token

Here is the snippet shown in the previews, as plain Rust:

```rust
use std::collections::HashMap;

const MAX_BAR: u32 = 42;

/// A tiny foo that may hold a bar.
#[derive(Debug, Clone)]
pub struct Foo<'a> {
    name: &'a str,
    bar: Option<u32>,
}

pub enum Bar { Empty, Full(u32) }

impl<'a> Foo<'a> {
    pub fn new(name: &'a str) -> Self {
        Self { name, bar: Some(MAX_BAR) }
    }

    // no bar, no party
    pub fn bar(&self) -> Bar {
        match self.bar {
            Some(n) if n > 0 => Bar::Full(n),
            _ => Bar::Empty,
        }
    }
}

fn main() {
    let mut foos: HashMap<&str, Foo> = HashMap::new();
    foos.insert("foo", Foo::new("foo"));
    let has_bar = foos.contains_key("bar");
    println!("foo={:?} bar={has_bar}\n", foos.get("foo"));
}
```

And how each piece of it gets colored:

| Token | Example | Dark | Light | Style |
| --- | --- | --- | --- | --- |
| Keyword | `pub` `fn` `match` `let` | `#e3a06e` | `#9c5a28` | |
| Function, method, macro | `new` `bar` `println!` | `#e6c384` | `#84651a` | |
| Attribute | `#[derive(Debug, Clone)]` | `#e6c384` | `#84651a` | |
| Type, enum, variant | `Foo` `Bar::Full` `Option` `u32` | `#8fb8a8` | `#3d7564` | |
| String | `"foo"` `"bar"` | `#a9b87c` | `#5f6e2e` | |
| Escape, regex | `\n` | `#8fb8a8` | `#3d7564` | |
| Number, constant, boolean | `42` `MAX_BAR` `true` | `#cf9fb0` | `#a04d6a` | |
| Property (field) | `name` `self.bar` | `#f1e7d8` | `#2a2018` | |
| `self` | `&self` | `#e3a06e` | `#9c5a28` | italic |
| Variable | `foos` `has_bar` | `#d2c1aa` | `#4a3a2c` | |
| Operator, punctuation | `->` `::` `{ }` `;` | `#a8967f` | `#7a6855` | |
| Comment | `// no bar, no party` | `#7d6e5d` | `#857461` | italic |
| Doc comment | `/// A tiny foo...` | `#8a7b69` | `#786754` | italic |

Markdown gets the same treatment: headings in bold bright cream (`#f1e7d8`), emphasis and list markers in ember, link URLs in italic sage.

## Editor and UI

| Element | Dark | Light |
| --- | --- | --- |
| Editor background | `#17130f` | `#f7f1e8` |
| Panels, tab bar, status bar | `#1e1712` | `#efe6d9` |
| Active line | `#1e1712` | `#f0e8dc` |
| Line numbers / active | `#574738` / `#d2c1aa` | `#b8a994` / `#4a3a2c` |
| Borders | `#2f241b` | `#ddd0bd` |
| Cursor, focus, selected border | `#e3a06e` | `#9c5a28` |
| Selection | `#e3a06e` at ~19% | `#d9894a` at 20% |
| Search match / active match | sand at 20% / ember at 35% | sand at 25% / ember at 40% |

Git and diagnostics follow the accents, so a glance at the gutter tells you what is going on:

| State | Dark | Light |
| --- | --- | --- |
| Added, success | olive `#a9b87c` | `#5f6e2e` |
| Modified, warning | sand `#e6c384` | `#84651a` |
| Deleted, error | clay `#e9866a` | `#b8452a` |
| Renamed | slate `#93a9bf` | `#4a6a8a` |
| Info | sage `#8fb8a8` | `#3d7564` |
| Conflict | ember `#e3a06e` | `#9c5a28` |

The integrated terminal uses the same palette for its ANSI colors, with brighter and dimmer versions of each accent, so `cargo` output looks like it belongs in the editor.

Collaborators each get their own cursor color, in this order: ember, olive, sage, rose, sand, slate, clay.

## Install

### From the Zed extensions

1. Open the command palette and run `zed: extensions`.
2. Search for **Dkdwn Warm** and install it.
3. Run `theme selector: toggle` and pick **Dkdwn Warm** or **Dkdwn Warm Light**.

### From source

```sh
git clone https://github.com/dkdwn/dkdwn-warm
```

Then in Zed, run `zed: install dev extension` and select the cloned folder.

### Follow the system appearance

In your `settings.json`:

```json
{
  "theme": {
    "mode": "system",
    "dark": "Dkdwn Warm",
    "light": "Dkdwn Warm Light"
  }
}
```

## Contributing

Spotted a token that looks off in your language, or a UI element that ignores the theme? Open an issue with a screenshot and the language you were editing.
