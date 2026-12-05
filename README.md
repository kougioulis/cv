[![LaTeX](https://img.shields.io/badge/LaTeX-00A0A0?logo=latex&logoColor=fff)](#)
[![License: LPPL](https://img.shields.io/badge/license-LPPL-blue.svg)](https://www.latex-project.org/lppl/)

Source code for my cv. 

A Makefile is provided for compiling the whole cv document.

1. Run `make` on the root directory to build the code into `cv.pdf`. Make sure to have `bibtex` and `pdflatex` installed locally.
2. Run `make clean` to remove auxiliary files (`.aux`,`.log`, `.xml` etc) from compilation.
3. Run `make cleanall` to remove everything including the generated `.pdf` files.

This repository is licensed under a [LaTeX project public license (LPPL), version 1.3c](https://www.latex-project.org/lppl/lppl-1-3c/).
