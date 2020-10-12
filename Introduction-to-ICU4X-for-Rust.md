`ICU4X` is an implementation of Internationalization Components of Unicode (ICU) intended to be modular, performant and flexible.

The library provides a layer of APIs for all software to enable internationalization capabilities.

To use `ICU4X` in the Rust ecosystem one can either add dependencies on selected components, or add a dependency on the meta-crate `icu` which brings a reasonable selection of components in the most user-friendly configuration of features.

In this tutorial we are going to start with the meta-crate and then introduce a customization.

# 1. Requirements

For this tutorial we assume the user has basic Rust knowledge. If acquiring it is necessary, Rust Book provides an excellent introduction.
We also assume that the user is familiar with terminal and have `git`, `rust` and `cargo` installed.

To verify that, open a terminal and check that the results are similar to:

```
user@host:~/projects/icu$ git --version
git version 2.27.0
user@host:~/projects/icu$ cargo --version
cargo 1.47.0 (f3c7e066a 2020-08-28)
```

# 2. Vendoring in ICU4X

`ICU4X`'s main meta pacakge is called `icu`, so to start using it, all one has to do it edit their `Cargo.toml` and add:

```toml
[dependencies]
icu = "0.1"
```

# 3. Accessing components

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

# 4. Data Management

While language identifier API is purely algorithmic, many internationalization APIs use data to perform operations. The most common data set used in Unicode Internationalization is called `CLDR` - `Common Locale Data Repository`.

Data management is a complex and non-trivial area which often requires customizations for particular environments and integrations into projects ecosystem.

The way `ICU4X` plugs into that dataset is one of its novelties aiming at making the data management more flexible and enable better integration in asynchronous environments.

In result, compared to most internationalization solutions, working with `ICU4X` and data is a bit more explicit. `ICU4X` provides a trait called `DataProvider` and a number of concrete APIs that implement that trait for different scenarios.
Users are also free to design their own providers that best fit into their ecosystem requirements.

In this tutorial we are going to use a synchronous file-system data provider which uses ICU4X format JSON resource files.

## Generating data

First, we're going to use JSON CLDR as our source data. JSON CLDR is an export of CLDR data into JSON maintained by Unicode.

For now, we'll need two subsets of that dataset - `core` and `dates`.

* `core` provides fundamental information about each locale, out of which we will care about plural rules.
* `dates` provides information about date formats for most modern locales.

```
cd ~/projects/icu
mkdir cldr-data
cd cldr-data
git clone https://github.com/unicode-cldr/cldr-core
git clone https://github.com/unicode-cldr/cldr-dates-modern
```

*Notice:* For dates we used a subset called `dates-modern` which provides dates for all modern languages. If you want to use all languages, replace `cldr-dates-modern` with `cldr-dates-full`.

Once we have the data cloned, its time to generate the data. For that purpose, we need to clone `ICU4X` since it provides the tool for doing so:

```
cd ~/projects/icu
git clone https://github.com/unicode-org/icu4x
cd icu4x/components/fs-data-provider
cargo run --features export-bin -- --cldr-core ~/projects/icu/cldr-data/cldr-core/ --cldr-dates ~/projects/icu/cldr-data/cldr-dates-modern --out ~/projects/icu/icu4x-data --all-keys
```

The last command is a bit dense, so let's dissect it.
* First, we call `cargo run` which runs a binary in the crate. In our case, `fs-data-provider` has only one binary, so cargo knows which one we mean.
* Then, we add a feature called `export-bin` which is required for the binary to work
* Then we use `--` to separate arguments to `cargo` from arguments to our app
* Then we pass `--cldr-core` and `--cldr-dates` with paths to our cloned versions of the data
* Then we pass `--out` directory which is where the generated ICU4X data will be stored
* Finally, we set `--all-keys` which specify that we want to export all keys available

After that step, it should be possible to navigate to `~/projects/icu/icu4x-data` and there should be a `manifest.json` file, and directories with data.

*Notice:* In this tutorial we export data as compact `JSON` which provides decent performance and readable data files. There are other formats and options for formatting of the data available. Please consult `cargo run --features export-bin -- --help` for details.

## Using Data

Now that we have the data generated, we can use an instance of an API that implements `DataProvider` pointing at the directory.

First, we need to register our choice of the provider in `Cargo.toml`:

```
[dependencies]
icu = "0.1"
icu_fs_data_provider = "0.1"
```

and then we can use it in our code:

```rust
use icu_fs_data_provider::FsDataProvider;

fn main() {
    let provider = FsDataProvider::try_new("~/projects/icu/icu4x-data")
        .expect("Failed to initialize Data Provider.");
}
```

# 5. Adding Non-Default Features

# 6. Summary