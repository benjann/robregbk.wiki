### The `\Index{}` command

For general advice on indexing see [`README-index.txt`](https://github.com/benjann/robregbk/blob/master/README-index.txt) (by Stata Press) in the home directory. To make indexing easier, however, `author.sty` provides an additional `\Index{}` command.

With that command you can simply type

    \Index{<term>}

instead of having to type 

    <term>\index{subject}{<term>}

where `<term>` is the term you want to index. 

If the index specification is different than the word to be printed in the text, you can use the optional argument. For example

    \Index[variance!asymptotic]{asymptotic variance}

would be equivalent to

    asymptotic variance\index{subject}{variance!asymptotic}

Furthermore, to index a range of pages, you could type

    \Index[influence function|(]{}
    ...
    \Index[influence function|)]{}

instead of 

    \index{subject}{influence function|(}
    ...
    \index{subject}{influence function|)}

### When working on a new chapter that is not yet integrated into the book

It is a good idea to take care of indexing while writing. To make the `\Index{}` command available, add definition

    \newcommand{\Index}[2][]{#2}

to the preamble of the document. You can then use `\Index{}` in the text without causing an error in LaTeX. The command will not do anything (apart from printing the provided word). However, once the new chapter is included into the book, `\Index{}` has a new definition and will add the specified term to the index.
