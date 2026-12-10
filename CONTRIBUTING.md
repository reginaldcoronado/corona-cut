\# Contributing to Corona Cut (`reginaldcoronado/corona-cut`)



Thank you for exploring \*\*Corona Cut (`v14.0.0`)\*\*! You are welcome to launch, download, and use the studio freely under the \[MIT License](LICENSE), or submit improvements for maintainer review.



\## Using or Downloading Corona Cut

\* \*\*Live Studio App:\*\* Open \[https://corona-cut.pages.dev/](https://corona-cut.pages.dev/) in any modern desktop or mobile browser.

\* \*\*Local Offline Copy:\*\* Click \*\*Code → Download ZIP\*\* on this repository and open `index.html` directly in your browser.



\## How to Contribute Code Improvements

Direct pushes to `main` are locked. To propose a feature, LUT preset, or bug fix:

1\. \*\*Fork\*\* this repository to your own GitHub account.

2\. Create a feature branch (`git checkout -b feat/your-improvement`).

3\. Keep all additions \*\*zero-dependency\*\* (pure HTML5, CSS3, HTML5 `<canvas>`, Web Audio API, and vanilla ES6+ JavaScript).

4\. Preserve isolated `coronacut\_v14\_\*` `localStorage` namespaces and maintain `?forge\_scene=...` handoff compatibility with \*\*Corona Forge\*\* (`corona-forge.pages.dev`).

5\. Open a \*\*Pull Request\*\* against `main` with clear browser verification steps. All PRs require maintainer review and approval before merging.

