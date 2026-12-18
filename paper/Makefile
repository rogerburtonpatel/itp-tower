LATEXMK = latexmk -pdf -interaction=nonstopmode -halt-on-error

.PHONY: all watch clean

all: outline.pdf

outline.pdf: outline.tex
	$(LATEXMK) outline.tex

watch:
	$(LATEXMK) -pvc outline.tex

clean:
	latexmk -C outline.tex
