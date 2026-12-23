NOTANGLEFLAGS.py=

MODULES+=	__init__.py cli.tex
MODULES+=	login.py login.tex
MODULES+=	courses.py courses.tex
MODULES+=	modules.py modules.tex
MODULES+=	users.py users.tex
MODULES+=	assignments.py assignments.tex
MODULES+=	rubrics.py rubrics.tex
MODULES+=	submissions.py submissions.tex
MODULES+=	grade.py grade.tex
MODULES+=	results.py results.tex
MODULES+=	calendar.py calendar.tex
MODULES+=	discussions.py discussions.tex
MODULES+= 	utils.py utils.tex
MODULES+=	quizzes.py quizzes.tex
MODULES+=	cache.py cache.tex
MODULES+=	links.py links.tex
MODULES+=	files.py files.tex
MODULES+=	content.py content.tex
MODULES+=	pages.py pages.tex
MODULES+=	syllabus.py syllabus.tex
MODULES+=	tutorial.py tutorial.tex

.PHONY: all
all: ${MODULES}

.INTERMEDIATE: cli.py
__init__.py: cli.py
	mv $< $@


.PHONY: clean
clean:
	${RM} ${MODULES}
	${RM} -r __pycache__


INCLUDE_MAKEFILES=../../../makefiles
include ${INCLUDE_MAKEFILES}/tex.mk
include ${INCLUDE_MAKEFILES}/noweb.mk
include ${INCLUDE_MAKEFILES}/pkg.mk
