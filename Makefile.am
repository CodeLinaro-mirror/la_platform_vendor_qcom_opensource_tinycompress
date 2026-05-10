SUBDIRS = include src

pkgconfig_DATA = tinycompress.pc

ACLOCAL_AMFLAGS = -I m4

h_sources = ${top_srcdir}/include/tinycompress/compress_ops.h \
            ${top_srcdir}/include/tinycompress/tinycompress.h \
            ${top_srcdir}/include/tinycompress/tinymp3.h \
            ${top_srcdir}/include/tinycompress/tinywave.h \
            ${top_srcdir}/include/tinycompress/version.h

library_includedir = $(includedir)/tinycompress/
library_include_HEADERS = $(h_sources)
