TEX=seminar

all:
	lualatex $(TEX).tex
	lualatex $(TEX).tex

clean:
	rm -f *.aux *.log *.nav *.snm *.toc *.out *.out *.vrb

show:
	evince $(TEX).pdf &

full: all clean show
