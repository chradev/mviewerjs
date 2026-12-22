#  mViewerJS 
**Part of the [O'Club (Omni-directional Skill Club)](https://www.radevs.net/chradev/O-Club/) open STEAM & Edge AI ecosystem.**

This is a project for a web multi-viewer written entirely in HTML and JavaScript. There are some more staff included in the current project. There are also some 3-rd party libraries with separate licensing. Some of the materials included are intended for children, and others are the result of my many years of work as a professional in the fields of physics, engineering, computer sciences and information technologies.

### Real-Time Markdown Translation Toolbar (new feature)

`mViewerJS` includes a lightweight, built-in client-side translation toolbar for rendered Markdown (`.md`) documents, allowing readers to switch languages on the fly without requiring browser extensions or backend services:

* **Instant Language Switching:** A floating toolbar (`| Orig | BG | EN | DE | FR | + |`) appears automatically in the top-right corner whenever a Markdown file is loaded, allowing users to translate content into their preferred language or revert to the original text (`Orig`) with a single click.
* **Customizable Language List:** Clicking the **`+`** button opens a selection menu with checkboxes for additional languages (Spanish, Italian, Russian, Ukrainian, Romanian, Greek, Turkish, Polish, Dutch, Portuguese, Japanese, Chinese, etc.). User selections are saved locally in the browser (`localStorage`).
* **Fast Mathematical Typography (KaTeX):** Supports inline (`$...$`, `\(...\)`) and display (`$$...$$`, `\[...\]`) LaTeX formulas rendered cleanly via KaTeX. A pre-parse regex guard protects formulas from Markdown formatting conflicts, while `notranslate` attributes preserve equations and inline code blocks during translation.
* **Per-Document Control & Code Protection:** Every document loads in its original language by default so readers maintain full control over when to translate, while code blocks (`<pre>`, `<code>`) are automatically protected (`notranslate`) to preserve syntax and formatting.

The main features of the mViewerJS is to help in the visualization of files like MD, PDF, MIDI, etc. The visualization is supported by a single file,  mviewerjs.html and includes:
- Markdown viewer
- PDF flip book viewer based on dFlip and ViewerJS libraries
- MP3 and MIDI support for PDF flip book visualization based on dFlip
- Visualization while playing MP3 and MIDI files
- [A poligon and Kock fractals viewer](pgviewer)

 The following libraries are used in the project:
 - <a href="https://github.com/bahadirdogru/Turn.js-5/tree/master" target="_blank"> bahadirdogru / Turn.js-5 </a>
 - <a href="https://github.com/dearhive/dearflip-js-flipbook" target="_blank"> dearhive / dearflip-js-flipbook </a>
 - <a href="https://github.com/jazz-soft/JZZ" target="_blank"> jazz-soft / JZZ </a>
 - <a href="https://github.com/hvianna/audioMotion-analyzer/tree/master" target="_blank"> hvianna / audioMotion-analyzer </a>
 - <a href="https://github.com/markedjs/marked" target="_blank"> markedjs / marked </a>
 - <a href="https://github.com/fengyuanchen/viewerjs" target="_blank"> fengyuanchen / viewerjs </a>


Find demo on: <a href="https://chradev.github.io/mviewerjs/" target="_blank">https://chradev.github.io/mviewerjs/</a>
 
