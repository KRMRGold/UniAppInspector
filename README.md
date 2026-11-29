# UniAppInspector

A reusable, low-code property inspector for supported applications. Discover meaningful settings, expose approved properties as understandable controls, and experience changes directly without editing source code.

## Project status

Exploratory design and reference-example setup; no verified runtime implementation yet.

- [Canonical design](Design.md)
- [Library preview reference](examples/library-preview/README.md)
- [HTML/CSS inspector playground](examples/html-playground/playground.html) — historical standalone experiment; element selection, CSS discovery, Tweakpane controls and HTML export. Download and open locally with trusted sample HTML only. Uses an external CDN for Tweakpane; not security-audited or runtime-verified. Optional reference, not a production dependency.
- [Working agreement](Working-Agreement.md)
- [Reusable integration guidance](https://github.com/KRMRGold/Meta-Modules/blob/main/modules/application-property-inspector.md)

## Direction

Shared property registry and validation core, standalone and embedded interfaces, explicit application adapters, live preview and reusable profiles. Applications remain authoritative; discovery does not grant write access.

First milestone: a controlled browser example based on the KMwebsite library preview. Next, validate reuse against a second application. No production framework, transport, AI dependency or automated deployment selected.
