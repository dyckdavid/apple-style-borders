cmake_minimum_required(VERSION 3.28...3.30)

include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/common/bootstrap.cmake" NO_POLICY_SCOPE)

project(${_name} VERSION ${_version})

option(ENABLE_FRONTEND_API "Use obs-frontend-api for UI functionality" OFF)
option(ENABLE_QT "Use Qt functionality" OFF)

include(compilerconfig)
include(defaults)
include(helpers)

add_library(${CMAKE_PROJECT_NAME} MODULE)

find_package(libobs REQUIRED)
target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE OBS::libobs)

# OBS 33 replaced gs_image_file4 with gs_image_file_ex (libnsgif 1.0).
get_target_property(_obs_includes OBS::libobs INTERFACE_INCLUDE_DIRECTORIES)
set(_apple_image_header "")
if(_obs_includes)
  foreach(_obs_inc IN LISTS _obs_includes)
    if(_obs_inc MATCHES "^\\$<")
      continue()
    endif()
    if(EXISTS "${_obs_inc}/graphics/image-file.h")
      set(_apple_image_header "${_obs_inc}/graphics/image-file.h")
      break()
    endif()
  endforeach()
endif()
if(_apple_image_header)
  file(READ "${_apple_image_header}" _apple_image_header_text)
  if(_apple_image_header_text MATCHES "gs_image_file_ex_init")
    target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE APPLE_GS_IMAGE_FILE_EX=1)
  endif()
endif()

if(ENABLE_FRONTEND_API)
  find_package(obs-frontend-api REQUIRED)
  target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE OBS::obs-frontend-api)
endif()

if(ENABLE_QT)
  find_package(Qt6 COMPONENTS Widgets Core)
  target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE Qt6::Core Qt6::Widgets)
  target_compile_options(
    ${CMAKE_PROJECT_NAME}
    PRIVATE $<$<C_COMPILER_ID:Clang,AppleClang>:-Wno-quoted-include-in-framework-header -Wno-comma>
  )
  set_target_properties(
    ${CMAKE_PROJECT_NAME}
    PROPERTIES AUTOMOC ON AUTOUIC ON AUTORCC ON
  )
endif()

target_include_directories(
  ${CMAKE_PROJECT_NAME}
  PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/src"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/common"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/filters"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/sources"
)

target_sources(
  ${CMAKE_PROJECT_NAME}
  PRIVATE
    src/plugin-main.c
    src/common/apple-chrome.c
    src/common/apple-effect.c
    src/common/apple-filter-util.c
    src/filters/apple-border-filter.c
    src/filters/apple-pip-filter.c
    src/filters/apple-frost-filter.c
    src/filters/apple-vignette-filter.c
    src/filters/apple-spotlight-filter.c
    src/sources/apple-backdrop-source.c
    src/sources/apple-lower-third-source.c
    src/sources/apple-soft-gradient-source.c
)

set_target_properties_plugin(${CMAKE_PROJECT_NAME} PROPERTIES OUTPUT_NAME ${_name})
