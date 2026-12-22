#dirs = libs cngpij cngpijmon ppd pstocanonij 
dirs = libs bscc2sts cnijnpr cngpij cngpijmnt pstocanonij backend backendnet cmdtocanonij cnijbe lgmon2

scripts=for dir in $(dirs); do\
			(cd $$dir; make $$target)|| exit 1;\
		done

all :
	$(scripts)

clean :
	target=clean; $(scripts)

install :
	target=install; $(scripts)

