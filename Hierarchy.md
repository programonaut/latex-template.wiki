**Input:**

```latex
\chapter{chapter}
\section{section}
\subsection{sub section}
\subsubsection{sub sub section}
```
**Output:**

![hierarchy-image](https://user-images.githubusercontent.com/47224024/98449617-37517280-2135-11eb-86d5-0534ca5cbf4b.png)

## Unnumbered sectioning

To get unnumbered chapters, parts, sections, subsections, etc, you just affix a `*` to the respective sectioning command.

**Input:**

```latex
\chapter*{chapter}
\section*{section}
\subsection*{sub section}
```
**Output:**

WIP

## Add unnumbered sectioning to table of contents

Note that unnumbered chapters, sections, etc are not included automatically in the table of contents. In case you need some of them to be included, you should insert an `\addcontentsline` instruction after each such sectioning command.

**Input:**

```latex
\chapter*{Chapter heading}
\addcontentsline{toc}{chapter}{Chapter heading}
```
**Output:**

WIP