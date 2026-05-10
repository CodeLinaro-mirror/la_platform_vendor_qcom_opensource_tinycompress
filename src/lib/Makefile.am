tinycompressdir = $(libdir)

tinycompress_LTLIBRARIES = libtinycompress.la
libtinycompress_la_SOURCES = compress.c compress_hw.c
libtinycompress_la_CFLAGS = -I$(top_srcdir)/include -DTINYCOMPRESS_PLUGIN_DIR=\"\"
libtinycompress_la_LIBADD = -ldl
libtinycompress_la_LDFLAGS = -shared -avoid-version

if USE_GLIB
libtinycompress_la_LIBADD += $(GLIB_LIBS)
libtinycompress_la_CFLAGS += $(GLIB_CFLAGS) -include glib.h
endif

if USE_G_STR_FUNC
libtinycompress_la_CFLAGS += -Dstrlcpy=g_strlcpy -Dstrlcat=g_strlcat
endif
