bin_PROGRAMS=acidcam
acidcam_SOURCES=acidcam-cli.cpp acidcam-cli.hpp acidcam-cli-main.cpp
AM_CPPFLAGS= -O2 -std=c++20  $(all_includes) $(CV_INCLUDES) $(AC_CFLAGS) $(MXWRITE_CFLAGS) $(METACALL_FLAGS)
acidcam_LDADD= $(AC_LIBS) $(MXWRITE_LIBS) $(CV_LIBS) $(METACALL_LDFLAGS) -ldl
