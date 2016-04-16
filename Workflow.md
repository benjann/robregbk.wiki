Hi Vincenzo and Catherine,

here are some notes about how to work on the book.

### Set up GitHub

I suggest you install the [GitHub Desktop](https://desktop.github.com/) program (also see [here](https://help.github.com/desktop/guides/getting-started/) for installation instructions). After installing, open the program and you should then be able to add the robregbk project (I think it's called "cloning"). You will need to specify where you want to store the project on your computer. Maybe also see [here](https://help.github.com/desktop/guides/contributing/). Possibly, the easiest way is to go to [https://github.com/benjann/robregbk](https://github.com/benjann/robregbk) in your browser and then click on the button that has a monitor and an arrow on it (next to the "Download ZIP" button).

### Start a new branch to make revisions

The main version of the book is in the master branch maintained by me. To make changes you need to create a new branch that can then be merged with the master branch after you have done your changes.

That is, before you start working on the files, click on "Crate New Branch" in the GitHub Desktop program and follow the instructions (maybe you will also have to hit "Sync") (also see [here](https://help.github.com/desktop/guides/contributing/)). You can then close GitHub Desktop and start working on the files.

After having done your revisions, reopen GitHub Desktop and "Commit" the changes to your branch (and possibly hit "Sync"). Then, if you want me to integrate your changes into the master branch, send a "Pull request" (i.e. a request for me to "pull" your changes into the master branch). Also see [here](https://help.github.com/) for general help on GitHub.

Conflicts can occur if we work on the same chapter simultaneously in different branches. The conflicts will be detected by GitHub, but they will have to be solved manually. Therefore, it might be a good idea to coordinate so that only one person is working on a specific chapter at the time.

### Working on the files

Please **do not** use Scientific Workplace or similar to work on any of the files as this will mess up the files. Use a regular text editor (TextMate, WinEdt, or whatever). The files are in UTF-8, do not change the encoding.

You will need the latest Stata `texdoc` version installed (as well as `sjlatex`, which is required by `texdoc`). In Stata type

    . ssc install texdoc, replace
    . net install sjlatex, from(http://www.stata-journal.com/production) replace

The robustbk project has two folders `do` and `stbook`. The `do` folder contains the `.texdoc` files (and some Stata datasets). The `.texdoc` files are the source files for the chapters. These are the files you have to work on! For example, if you want to make changes to chapter 2, work on `chapter2.texdoc` using a text editor (that is, **do not** directly work on `chapter2.tex` in the `stbook` folder). After having made your changes, open Stata, change to the appropriate directory and type

    . texdoc do chapter2.texdoc

This will process `chapter2.texdoc` and update `chapter2.tex` in folder `stbook`. (In my text editor I use a keyboard shortcut that calls Stata in the background and runs texdoc. The command sent to the operating system looks about as follows `StataMP -q -e texdoc do $TM_FILEPATH, cd` where `$TM_FILEPATH` contains the path and name of the file I am currently working on.) You can also use `main.do` to process the chapters.

At the beginning of each `.texdoc` file, there is a `texdoc init` command that specifies some settings. For example, for chapter 1 the command looks as follows:

    texdoc init ../stbook/chapter1.tex, replace logdir(dof/1) nodo ///
         grdir(eps/1) gropts(as(eps pdf) epsfig figure(h!))

Note the `nodo` option. This tells texdoc not to rerun the Stata sections (graphs, examples and such). If you only work on the text, the `nodo` option is great. However, if you work on the Stata sections or for example change the order of Stata sections, you will need to process the file at least once without the `nodo` option.

The `stbook` folder contains all files of the book. If you want to compile the PDF of the book you need to apply your LaTeX compiler to `main.tex` in `stbook` (however, do not change the contents of `main.tex`).

In general, you will just work on the files in `do` and will not need to do anything to the files in `stbook`. However, here's a list of files in `stbook` that you may need to edit:

* `main.bib`: the bibliography (I use BibDesk to edit the file, but you may also directly edit the file in a text editor)
* `author.sty`: custom LaTeX settings
* `main_inc.tex`: which chapters to include in the book
* `title.tex`: the title page
* `acknowledge.tex`: acknowledgements page
* `preface.tex`: the preface
* `notation.tex`: the notation and typesetting pages
* `part1.tex`: title page of part 1
* `part2.tex`: title page of part 2
* `part3.tex`: title page of part 3
* `part4.tex`: title page of part 4
* `appendix.tex`: the Appendix

All other files in `stbook` should not need editing.
