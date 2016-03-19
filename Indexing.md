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

If you want to use `\Index{}` without actually creating the index entries, simply define the command as

    \newcommand{\Index}[2][]{#2}

The command will then only print the provided word but do nothing else.
