#  mViewerJS 
**Part of the [O'Club (Omni-directional Skill Club)](https://www.radevs.net/chradev/O-Club/) open STEAM & Edge AI ecosystem.**

This is a project for a web multi-viewer written entirely in HTML and JavaScript. There are some more staff included in the current project. There are also some 3-rd party libraries with separate licensing. Some of the materials included are intended for children, and others are the result of my many years of work as a professional in the fields of physics, engineering, computer sciences and information technologies.

### Real-Time Markdown Translation & Math Rendering (new feature)

Now `mViewerJS` provides a plenty of zero-backend client-side enhancements for Markdown (`.md`) documents. After the latest changes, it has become a pure HTML and JavaScript web multi-viewer built for STEAM education, engineering, physics, and computer science resources with true multilingual and LaTeX support:

-   **Instant Translation Toolbar:** A floating bar (`| Orig | BG | EN | DE | FR | + |`) appears in the top-right corner when viewing Markdown files, enabling on-demand translation and instant reversion to the original text (`Orig`).
-   **Custom Languages & Caching:** Clicking **`+`** lets readers add extra languages saved in `localStorage`, while session caching speeds up repeated switching.
-   **KaTeX Math Typography:** Renders inline (`$...$`, `\(...\)`) and display (`$$...$$`, `\[...\]`) LaTeX formulas cleanly via KaTeX, using pre-parse regex guards to protect equations and code blocks.
-   **Table & Print Integrity:** Preserves table borders and inline code styling across translations, and hides the toolbar in `@media print` for clean **Print to PDF** exports.
-   **New library added**: The open-source <a href="https://cdnjs.com/libraries/KaTeX" target="_blank">KaTeX library ver. 0.19.1</a> is added to support Math typography.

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
 
