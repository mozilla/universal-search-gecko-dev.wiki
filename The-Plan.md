We want to replace the XUL autocomplete dropdown with an iframe, so that we can iterate rapidly on the search experience, including experimenting via A/B tests with tiny subsets of users.

How do we get there?

There are 3 IDLs we care about:
  - `nsIAutoCompleteInput`, represents an input field to which the popup is attached
  - `nsIAutoCompletePopup`, represents a popup that contains autocomplete results
  - `nsIAutoCompleteController`, manages fetching search data from the relevant service and shoving it into the popup

The current implementations are:
- `nsIAutoCompleteInput`:
  - language: XBL
  - file: `toolkit/content/widgets/autocomplete.xml`
  - location in file: the combobox with id="autocomplete"
- `nsIAutoCompletePopup`:
  - language: XBL
  - file: `toolkit/content/widgets/autocomplete.xml`
  - location in file: 2 implementations: `autocomplete-base-popup` and `autocomplete-rich-result-popup`
- `nsIAutoCompleteController`:
  - language: C++
  - file: `toolkit/components/autocomplete/nsAutoCompleteController.cpp`

The plan:

If the contents of the popup are rendered in an iframe, rather than in XUL, then the simplest approach is to replace the XBL AutoCompletePopup implementation with a JS + XUL Popup where the XUL is just a wrapper around a `<browser>` element that sources the iframe. I imagine we'd check popup state or currently-selected index via postmessage queries to the iframe page. (Technically, we could implement a new Popup in XBL...but XBL is so difficult to work with that it would almost certainly be slower and buggier.)

Based on an initial read through the code, it looks like the existing controller doesn't mess with the Popup's internals, so hopefully this could be the shortest path to a working, preffed-off implementation in Nightly.

I'll keep this up to date and we can discuss on the universal-search mailing list - Jared (@6a68)