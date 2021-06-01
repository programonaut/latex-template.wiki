## Create a bibliography
To quote in LaTeX you have to create a bibliography file. In the template it can be found in the folder 'Directorys' and here you can add literature. An entry needs to have the following format:
```latex
@book{key,
 author = {author},
 year = {year},
 title = {title},
 .
 .
 .
}
```
To make this process easier, you can use other tools like 'Citavi' to create this file for you, and keep your bibliography up to date.

### Add note/comment in bibliography

```latex
@book{key,
 author = {author},
 year = {year},
 title = {title},
 note = {note after title}
 addendum = {note at the ent of the entry}
 .
 .
 .
}
```
Field       | effect
---         | ---
note        | note/comment is printed behind the title in the bibliography entry
addendum    | note/comment is printed at the very end of the bibliography entry

**WIP - How to use Citavi with LaTeX**
## Cite media

**Input:**
```latex
In this part of the text I cite a test entry.\cite{test}

% bibliography entry:
% @book{test,                                   %this is the key used in \cite{key}
%  author = {Author},
%  title = {Tile},
%  year = {2020}
% }
```
**Output:**

In the text you will get a reference to bibliography entry.

![image](https://user-images.githubusercontent.com/47224024/98483378-13129600-2208-11eb-99d9-3a2462ec0ca7.png)

In the bibliography you will get an entry for your media.

![image](https://user-images.githubusercontent.com/47224024/98483425-74d30000-2208-11eb-8372-0dad34fe5f43.png)

## Change the citation style

In the '[Cite entrys](#cite-entrys)' section, the citation style 'numeric-comp' was used, but you can change this to whatever you like. To find a list of possible citation styles go [here](https://www.overleaf.com/learn/latex/Biblatex_bibliography_styles).

To change the citation style in the template open the file 'Vorlage.tex' and search for the line `\usepackage[style=...]{biblatex}` in the 'Standard Packages' section. To change the citation style use a possible entry and add it after the '='.
> Example: `\usepackage[style=numeric-comp]{biblatex}`.

## Reference page(s)

In the text you will get a reference to the bibliography entry and to the referenced page.

### Single page

**Input:**
```latex
\cite[1]{doku}
```

**Output:**

WIP

### Two pages

**Input:**
```latex
\cite[1\psq]{doku}
```

**Output:**

WIP

### Three pages

**Input:**
```latex
\cite[1\psqq]{doku}
```

**Output:**

WIP

### Four and more pages

**Input:**
```latex
\cite[1-4]{doku}
```

**Output:**

WIP
