Making presentations
====================
Make a subfolder in `slides/` with a rough description of the presentation (e.g. the title). Don't use spaces! Copy `slides/setup.tex`, `slides/template.tex` and `slides/Makefile` into your newly created folder and start editing there. We have made a shell script to automate this, which you can run within the `slide` folder:

> sh make-presentation.sh NAME_OF_PRESENTATION

To turn your magnificent LaTeX code into a marvelous PDF, run the following command within the folder of the presentation:

> make slides.pdf

If nothing went wrong, you will now have a file called `slides.pdf`.

LaTeX 101
=========

The number one reference for LaTeX is its [Not So Short Introduction](https://tobi.oetiker.ch/lshort/lshort.pdf). Particularly relevant sections:
* Chapter 3: typesetting mathematical formulae
    * 3.10 (p. 75-82): list of mathematical symbols

If you want to start drawing simple figures, you can use TikZ and PGFPlots: [manual](http://www.texample.net/media/pgf/builds/pgfmanualCVS2012-11-04.pdf). For graphs or more elaborate plots, it is probably easier to use Python or MATLAB.