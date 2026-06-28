TEX=seminar

all:
	lualatex $(TEX).tex
	lualatex $(TEX).tex

clean:
	rm -f *.aux *.log *.nav *.snm *.toc *.out *.out *.vrb

show:
	powershell.exe -NoProfile -Command "Invoke-Item '`wslpath -w $(TEX).pdf`'" &

full: all clean show
