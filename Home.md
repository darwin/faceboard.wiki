## Faceboard is a collaborative board for groups.

Faceboard is supposed to act as an online hub for content relevant to a group of people. It can be viewed as a JSON-driven mini-CMS with some specific tools for ad-hoc groups of travelers (e.g. [hackerparadise.org](http://hackerparadise.org) or [thesurfoffice.com](http://thesurfoffice.com)). But you are of course free to invent your own usage scenarios.

### Overview

Under selected board you can add tabs with various content. Content could be embedded via iframes or fetched from web via HTTP. Faceboard also offers its own boards which can be configured via JSON (friendly editing is on our road map).

### Currently supported boards

* **people** - a list of people presented as polaroid-style photos with additional info
* **iframe** - embedded IFRAME
* **webget** - inlined HTML content fetched via HTTP GET ajax request
* **inkpad** - inlined HTML from collaborative markdown editor: [http://inkpad.io](http://inkpad.io)
* **gist** - inlined HTML/markdown content from [Gihub's gist](http://gist.github.com)
* **generic** - inlined HTML stored in faceboard's data JSON

### More details

* [Data format description](format)
* [Custom domains](custom-domains)