.PHONY: all clean realclean

TEXFILES = $(shell echo *.tex)
LATEX = pdflatex -halt-on-error -file-line-error
TRANS = "\PassOptionsToClass{trans}{beamer}\input{main}"
#TRANS = "\input{main}"

pf2024.pdf: $(TEXFILES)
	rm -f contents.tex
	echo '\input{memory_management.tex}' >> contents.tex
	echo '\input{polymorphism.tex}' >> contents.tex
	$(LATEX) -jobname=c++bicocca2026 main
	$(LATEX) -jobname=c++bicocca2026 main
	rm contents.tex

clean:
	rm -f *.out *.aux *.nav *.toc *.vrb *.log *.snm contents.tex

realclean: clean
	rm -f *.pdf
