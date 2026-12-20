# Minimal Windows build for libspiro; upstream only ships autotools.
cmake_minimum_required(VERSION 3.15)

file(READ "${CMAKE_CURRENT_SOURCE_DIR}/configure.ac" _ac)
string(REGEX MATCH "m4_define\\(\\[spiro_major_version\\], \\[([0-9]+)\\]\\)" _ "${_ac}")
set(LS_VERSION_MJ "${CMAKE_MATCH_1}")
string(REGEX MATCH "m4_define\\(\\[spiro_minor_version\\], \\[([0-9]+)\\]\\)" _ "${_ac}")
set(LS_VERSION_MN "${CMAKE_MATCH_1}")
if(NOT LS_VERSION_MJ OR NOT LS_VERSION_MN)
  message(FATAL_ERROR "Could not parse libspiro version from configure.ac")
endif()

project(libspiro VERSION ${LS_VERSION_MJ}.${LS_VERSION_MN} LANGUAGES C)

file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/spiro-config.h"
"#ifndef _SPIRO_CONFIG_H
#define _SPIRO_CONFIG_H 1
#define HAVE_HYPOT 1
#define HAVE_ISFINITE 1
#define LS_VERSION_MJ ${LS_VERSION_MJ}
#define LS_VERSION_MN ${LS_VERSION_MN}
#define LS_VERSION_STR \"${LS_VERSION_MJ}.${LS_VERSION_MN}\"
#define IS_FINITE(x) isfinite(x)
#endif
")

set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)
add_library(spiro SHARED spiro.c bezctx.c spiroentrypoints.c)
target_include_directories(spiro PRIVATE "${CMAKE_CURRENT_BINARY_DIR}" "${CMAKE_CURRENT_SOURCE_DIR}")
target_compile_definitions(spiro PRIVATE _USE_MATH_DEFINES)

include(GNUInstallDirs)
install(TARGETS spiro
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})
install(FILES bezctx.h spiro.h spiroentrypoints.h DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

set(prefix "${CMAKE_INSTALL_PREFIX}")
set(exec_prefix "\${prefix}")
set(libdir "\${exec_prefix}/${CMAKE_INSTALL_LIBDIR}")
set(includedir "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
set(datarootdir "\${prefix}/${CMAKE_INSTALL_DATAROOTDIR}")
set(mandir "\${datarootdir}/man")
set(VERSION "${LS_VERSION_MJ}.${LS_VERSION_MN}")
configure_file(libspiro.pc.in "${CMAKE_CURRENT_BINARY_DIR}/libspiro.pc" @ONLY)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/libspiro.pc" DESTINATION ${CMAKE_INSTALL_LIBDIR}/pkgconfig)
