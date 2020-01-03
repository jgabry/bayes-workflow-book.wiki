This page records all decisions made w/r/t how to write and distribute versions of this book.

1. single version of the actual book narrative
   - currently book is written in Rmarkdown, using knitr to build the book

2. parallel implementations of all code chunks for R and Python (possibly other languages, e.g. julia)
   - investigate package [reticulate](https://rstudio.github.io/reticulate/articles/r_markdown.html)
   to add equivalent python chunks  - then figure out how choose between python/r when generating book.

3. ability to generate interactive jupyter notebooks for online classrooms
   - how to go from knitr to jupyter notebooks?  automatically?

