Making presentations
====================
Make a subfolder in `slides/` with a rough description of the presentation (e.g. the title). Don't use spaces! Copy `slides/setup.tex`, `slides/template.tex` and `slides/Makefile` into your newly created folder and start editing there. We have made a shell script to automate this, which you can run within the `slides/` folder:

> sh make-presentation.sh NAME_OF_PRESENTATION

This will create a new folder `slides/NAME_OF_PRESENTATION` that will serve as your working directory. You can freely modify files in this directory. To avoid losing a lot of work by accident, make sure you use the many advantages of version control available in [[git]].

To make slides, you have to edit two files, **title.tex** and **content.tex**. `title.tex` contains the title of the presentation, and is extremely simple to create. Sample content:

> \title{title of my presentation}

`content.tex` contains your slides, sections and everything else. For a simple example, look at the files in **simple-example-presentation**.


Finally, to turn your magnificent LaTeX code into a marvelous PDF, run the following command within the folder of the presentation:

> make slides.pdf

If nothing went wrong, you will now have a file called `slides.pdf`. We recommend testing whether your LaTeX code works by compiling the slides after every frame you design (= run `make slides.pdf`). If you make a lot of frames without compiling it is far more difficult to debug if an error is introduced somewhere. Once you get the hang of LaTeX you don't have to do this all the time anymore.

LaTeX 101
=========

The number one reference for LaTeX is its [Not So Short Introduction](https://tobi.oetiker.ch/lshort/lshort.pdf). Particularly relevant sections:
* Chapter 3: typesetting mathematical formulae
    * 3.10 (p. 75-82): list of mathematical symbols

If you want to start drawing simple figures, you can use TikZ and PGFPlots: [manual](http://www.texample.net/media/pgf/builds/pgfmanualCVS2012-11-04.pdf). For graphs or more elaborate plots, it is probably easier to use Python or MATLAB.

In LaTeX, every slide is called a *frame*. The code for a single slide is as follows

    \begin{frame}
    \frametitle{Title}
    content
    \end{frame}

You can turn a single frame into multiple slides via the `\pause` command. This allows you to make slides that sequentially add content (e.g. new items).