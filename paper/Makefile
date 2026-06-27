# Compilador LaTeX local — usa tectonic (recomendado) o latexmk/pdflatex.
# Uso:
#   make            -> compila main.pdf con tectonic (resuelve bib + refs solo)
#   make watch      -> recompila al guardar (tectonic -X watch)
#   make pdflatex   -> ruta alternativa con pdflatex + bibtex (si no hay tectonic)
#   make clean      -> borra artefactos intermedios

PAPER = main

.PHONY: all watch pdflatex clean

all:
	tectonic -X compile $(PAPER).tex --keep-logs

watch:
	tectonic -X watch

pdflatex:
	pdflatex -interaction=nonstopmode $(PAPER).tex
	bibtex $(PAPER)
	pdflatex -interaction=nonstopmode $(PAPER).tex
	pdflatex -interaction=nonstopmode $(PAPER).tex

clean:
	rm -f $(PAPER).aux $(PAPER).bbl $(PAPER).blg $(PAPER).log \
	      $(PAPER).out $(PAPER).toc $(PAPER).fls $(PAPER).fdb_latexmk
