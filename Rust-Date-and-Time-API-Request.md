In ICU4X 0.1 we introduce a `DateTimeFormat` API for formatting date and time into human readable formats. That API is shaped after [`ICU4C`](http://userguide.icu-project.org/formatparse/datetime), [`ICU4J`](https://unicode-org.github.io/icu-docs/apidoc/released/icu4j/com/ibm/icu/text/DateFormat.html) and [`ECMA-402`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat).

In order to clearly separate the concerns, we are leaving a challenging task of designing a complete solution for date and time management to the Rust community, and we can only formulate the request for what API ICU4X will need to format such structure.

For that purpose we introduce a [`DateTimeType`](https://github.com/zbraniecki/icu4x/blob/master/components/datetime/src/date.rs#L36) which serves as an entry point for any date/time API, and a concrete [`MockDateTime`](https://github.com/zbraniecki/icu4x/blob/master/components/datetime/src/date.rs#L57) for testing purposes.

# Separation of Concerns

The trait and struct used in `ICU4X` 0.1 are significantly oversimplified compared to real needs of handling global dates and times, and as such should serve more as an entry to a conversation for the whole community than an example of a solution.
Through it, we merely want to help the community understand the intended separation of concerns - date and time management should not be overlapped with formatting of the data.

Both tasks are very challenging and the history of Software Industry is filled with half-finished or badly designed APIs that attempted to "start small" and "scale" - a model which unfortunately doesn't work well for either of the two tasks.

We believe `ICU4X`'s model will handle the formatting portion correctly with ergonomics, performance and quality backed by [`Unicode`](https://home.unicode.org/) and [`CLDR`](http://cldr.unicode.org/) projects.

The task of designing an API for managing dates and times in all calendar systems, with proper timezones, etc. is left to the community to handle.

# Date and Time Management

There are surprisingly few examples of good date and time APIs in the industry that we feel confident to recommend. We strongly believe that the history of JavaScript [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date), C++ [`std::chrono`](https://en.cppreference.com/w/cpp/chrono) or Java [`LocalDateTime`](https://docs.oracle.com/javase/tutorial/datetime/iso/datetime.html) and a long history of shortcomings and limitations of them serve as a cautionary tale for anyone aiming to design a reference one for Rust.

In particular, we believe that correct date and time management API must include `calendar` and `timezone`.
It is our experience that such functionality is incredibly hard to retrofit into an existing API. Therefore it is our belief that such functionality must be planned very early in the API design.
We do not see any crate in the current ecosystem that covers those two features.

# Temporal

One example of an API that is being meticulously designed to handle the scope correctly is [EcmaScript Temporal Proposal](https://tc39.es/proposal-temporal/docs/index.html). We encourage everyone interested in the topic to read through the [Design Doc](https://github.com/tc39/proposal-temporal/blob/main/docs/calendar-draft.md) for it.

It is our hope that we can collaborate together to provide a complete date and time solution for management and formatting together.