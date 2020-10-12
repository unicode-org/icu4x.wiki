`ICU4X` is an implementation of Internationalization Components of Unicode (ICU) intended to be modular, performant and flexible.

The library provides a layer of APIs for all software to enable internationalization capabilities.

To use `ICU4X` in the Rust ecosystem one can either add dependencies on selected components, or add a dependency on the meta-crate `icu` which brings a reasonable selection of components in the most user-friendly configuration of features.

In this tutorial we are going to start with the meta-crate and then introduce a customization.

# 1. Vendoring in ICU4X

`ICU4X`'s main meta pacakge is called `icu`, so to start using it, all one has to do it edit their `Cargo.toml` and add:

```toml
[dependencies]
icu = "0.1"
```

# 2. Accessing components

`ICU4X` comes with variety of components allowing to manage various facets of software internationalization.
Most of those features depend on the selection of a `Language Identifier` which is a particular combination of language, script, region with optional variants. An examples of such locales are `en-US` (American English), `sr-Cyrl` (Serbian with Cyrylic script) or `es-AR` (Argentinian Spanish).

`LanguageIdentifier` is a low level struct which is commonly used to represent user selection, available localization data and management between them.
In `ICU4X` `LanguageIdentifier` is a part of the `locale` component. If the user needs just this one feature, they can use `icu_locale` crate as a dependency, but since here we already added dependency on `icu`, we can refer to it via `icu::locale`:

```rust
use icu::locale::LanguageIdentifier;

fn main() {
    let lang_id: LanguageIdentifier = "ES-AR".parse()
        .expect("Failed to parse language identifier.");

    if lang_id.language() == "es" {
        println!("¡Hola amigo!");
    }

    println!("You are using: {}", lang_id);
}
```

*Notice:* `ICU4X` canonicalized the language identifier's syntax which uses lowercase letter for the language portion.

# 3. Using Data

# 4. Adding Non-Default Features

# 5. Summary