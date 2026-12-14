NOTANGLEFLAGS.py=

MODULES+=			__init__.py
MODULES+=			gradealiases.py
MODULES+=			surveys.py
MODULES+=			conjunctavg.py
MODULES+=			disjunctmax.py
MODULES+=			maxgradesurvey.py
MODULES+=			conjunctavgsurvey.py
MODULES+=			tilkryLAB1.py
MODULES+=			datorprov.py
MODULES+=			exam.py
MODULES+=			participation.py

.PHONY: all
all: grades.tex
all: gradealiases.tex
all: surveys.tex
all: conjunctavg.tex
all: disjunctmax.tex
all: maxgradesurvey.tex
all: conjunctavgsurvey.tex
all: tilkryLAB1.tex
all: datorprov.tex
all: exam.tex
all: participation.tex
all: ${MODULES}

grades.tex: gradealiases.tex
grades.tex: surveys.tex
grades.tex: conjunctavg.tex
grades.tex: disjunctmax.tex
grades.tex: maxgradesurvey.tex
grades.tex: conjunctavgsurvey.tex
grades.tex: tilkryLAB1.tex
grades.tex: datorprov.tex
grades.tex: exam.tex
grades.tex: participation.tex

__init__.py: init.py
	${MV} $^ $@

.INTERMEDIATE: init.py
init.py: grades.nw
	${NOTANGLE.py}


.PHONY: clean
clean:
	${RM} grades.tex
	${RM} ${MODULES}
	${RM} init.py
	${RM} -r __pycache__


INCLUDE_MAKEFILES=../../../makefiles
include ${INCLUDE_MAKEFILES}/tex.mk
include ${INCLUDE_MAKEFILES}/noweb.mk
include ${INCLUDE_MAKEFILES}/pkg.mk
