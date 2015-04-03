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

### The plan:

#### First step

What we really care about, initially, is rendering the popup contents in an iframe, rather than in XUL. It seems the simplest approach is to replace the XBL AutoCompletePopup implementation with a JS implementation, and use just enough XUL to get a `<browser>` element inserted in place of the popup body. To get/set popup state, for instance, check the currently-selected index, we can use postmessage (components/modules/WebChannel.jsm). Technically, we could implement a new Popup in XBL...but XBL is so difficult to work with that it would almost certainly be slower and buggier.

In terms of code architecture/patterns, putting a WebChannel inside a Popup implementation does make sense: we are abstracting a popup, it just happens to involve some messaging to an iframe. On the other hand, it might be cleaner to abstract out the postmessage code into a helper class, since it's not really part of the Popup contract/definition. The postmessage API created for the proof of concept branch is documented [here](https://gist.github.com/6a68/48bf56e5b66e8631b522). I'll have to look into what abstractions are used elsewhere in the codebase, maybe in the Firefox Accounts or Loop code.

Based on an initial skim, it looks like the existing controller doesn't mess with the Popup's internals, so hopefully this could be the shortest path to a working, preffed-off implementation in Nightly.

I haven't looked through the test code yet, so I'm not sure what the simplest approach will be there.

#### Beyond the first step: adding additional data

We want to send data to the Popup from additional services, for example, search suggestion, favicon, or places data. We already do this in [the proof of concept branch(https://github.com/mozilla/universal-search-gecko-dev/tree/first-throwaway-prototype).

To add data cleanly, we'll need to add these services to the Controller. I want to minimize the amount of time I spend in C++, so I'll probably create a JS helper class that sits between the Controller and any services, assembles whatever data we want to send to the Popup, and have the C++ Controller simply send the pre-assembled packet down, rather than having the Controller directly access services and data.


(I'll keep this up to date and we can discuss on the universal-search mailing list - Jared (@6a68))