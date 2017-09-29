## LaTeX

LaTeX is a popular system for writing technical documents, especially those
containing mathematical notation.  We discussed two major topics related to
LaTeX: regular document preparation and presentation preparation using a
package called _beamer_.

#### Important links

* http://overleaf.com/ : A web-based LaTeX authoring system.

### Documents

LaTeX documents typically have two parts: the _preamble_ and the _body_.  

The preamble contains all of the document setup and configuration: loading packages,
redefining things like margins, environments, etc..., and setting document
metadata like the title, author, date, and so on.

The body of the document contains the actual content that is rendered when
the .tex file is converted into a PDF file.

```latex
\documentclass{article}

%% preamble material here

\begin{document}

%% body material here

\end{document}
```

### Presentations