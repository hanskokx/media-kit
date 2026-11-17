# This file is a part of media_kit (https://github.com/media-kit/media-kit).
#
# Copyright © 2021 & onwards, Hitesh Kumar Saini <saini123hitesh@gmail.com>.
# All rights reserved.
# Use of this source code is governed by MIT license that can be found in the LICENSE file.

cmake_minimum_required(VERSION 3.14)

# This option is read by the other packages which are part of package:media_kit.
option(MEDIA_KIT_LIBS_AVAILABLE "package:media_kit libraries are available." ON)

set(PROJECT_NAME "media_kit_libs_windows_video")
project(${PROJECT_NAME} LANGUAGES CXX)

# Opt in to policies supported by Flutter's minimum CMake version without
# requiring policies introduced by newer CMake releases.
cmake_policy(VERSION 3.14...3.25)

# Deal with MSVC incompatiblity
add_compile_definitions(_DISABLE_CONSTEXPR_MUTEX_CONSTRUCTOR)

# ------------------------------------------------------------------------------
function(download_and_verify_sha256 url sha256 locationForArchive)
  if(EXISTS "${locationForArchive}")
    file(SHA256 "${locationForArchive}" ARCHIVE_SHA256)

    if(NOT "${sha256}" STREQUAL "${ARCHIVE_SHA256}")
      file(REMOVE "${locationForArchive}")
      message(STATUS "SHA-256 mismatch. File deleted.")
    endif()
  endif()

  if(NOT EXISTS "${locationForArchive}")
    message(STATUS "Downloading archive from ${url}...")
    file(
      DOWNLOAD
      "${url}"
      "${locationForArchive}"
      EXPECTED_HASH "SHA256=${sha256}"
      STATUS DOWNLOAD_STATUS
      TLS_VERIFY ON
      TIMEOUT 300
      INACTIVITY_TIMEOUT 30
    )
    list(GET DOWNLOAD_STATUS 0 DOWNLOAD_STATUS_CODE)
    list(GET DOWNLOAD_STATUS 1 DOWNLOAD_STATUS_MESSAGE)

    if(NOT DOWNLOAD_STATUS_CODE EQUAL 0)
      file(REMOVE "${locationForArchive}")
      message(
        FATAL_ERROR
        "Failed to download ${url}: ${DOWNLOAD_STATUS_MESSAGE}"
      )
    endif()
  endif()

  file(SHA256 "${locationForArchive}" ARCHIVE_SHA256)

  if(NOT "${sha256}" STREQUAL "${ARCHIVE_SHA256}")
    message(
      FATAL_ERROR
      "${locationForArchive} SHA-256 verification failed."
    )
  endif()

  message(STATUS "${locationForArchive} SHA-256 verification successful.")
endfunction()

# Find 7zip for extracting the libmpv and ANGLE archives.
find_program(SEVENZ_EXECUTABLE NAMES 7z 7za)

# libmpv 0.41.0 release artifacts.
set(LIBMPV_RELEASE "20261031")
set(LIBMPV_BUILD_DATE "20261031")
set(LIBMPV_REVISION_SHORT "41f6a64506")

if("${FLUTTER_TARGET_PLATFORM}" STREQUAL "windows-x64")
  set(LIBMPV_ARCH "x86_64")
  set(
    LIBMPV_SHA256
    "c510de8579c416589940a371fcd16b7559205ff9df22bb5d140ea1be0da229b8"
  )
elseif("${FLUTTER_TARGET_PLATFORM}" STREQUAL "windows-arm64")
  set(LIBMPV_ARCH "aarch64")
  set(
    LIBMPV_SHA256
    "497841ee27697d816ff3aa14a0e1cce0ce639b593d28b53fb4e06e4410c37df6"
  )
else()
  message(
    FATAL_ERROR
    "Unsupported FLUTTER_TARGET_PLATFORM for libmpv: "
    "${FLUTTER_TARGET_PLATFORM}. Expected windows-x64 or windows-arm64."
  )
endif()

set(
  LIBMPV
  "mpv-dev-${LIBMPV_ARCH}-${LIBMPV_BUILD_DATE}-git-${LIBMPV_REVISION_SHORT}.7z"
)
set(
  LIBMPV_URL
  "https://github.com/Carapacik/libmpv-win32-video-cmake/releases/download/${LIBMPV_RELEASE}/${LIBMPV}"
)

# TEMPORARY: the windows-arm64 libmpv from the 20261031 release fails to load
# on Windows on ARM (LoadLibrary error 193). Keep using the 20241021 build,
# which has the same archive layout, for ARM64 until that is sorted out.
if("${FLUTTER_TARGET_PLATFORM}" STREQUAL "windows-arm64")
  set(LIBMPV "mpv-dev-aarch64-20241021-git-0f78584.7z")
  set(
    LIBMPV_URL
    "https://github.com/media-kit/libmpv-win32-video-cmake/releases/download/20241021/${LIBMPV}"
  )
  set(
    LIBMPV_SHA256
    "d445d02ab2ee60b1b5988f08ce4d2394cdcc594e98321b746a313313e96133ae"
  )
endif()

set(LIBMPV_ARCHIVE "${CMAKE_BINARY_DIR}/${LIBMPV}")
set(LIBMPV_SRC "${CMAKE_BINARY_DIR}/libmpv")
set(LIBMPV_INCLUDE_DIR "${LIBMPV_SRC}/include/mpv")
set(LIBMPV_IMPORT_LIBRARY "${LIBMPV_SRC}/libmpv.dll.a")
set(LIBMPV_RUNTIME_LIBRARY "${LIBMPV_SRC}/libmpv-2.dll")

download_and_verify_sha256(
  "${LIBMPV_URL}"
  "${LIBMPV_SHA256}"
  "${LIBMPV_ARCHIVE}"
)

set(
  LIBMPV_REQUIRED_FILES
  "${LIBMPV_INCLUDE_DIR}/client.h"
  "${LIBMPV_INCLUDE_DIR}/render.h"
  "${LIBMPV_INCLUDE_DIR}/render_gl.h"
  "${LIBMPV_INCLUDE_DIR}/stream_cb.h"
  "${LIBMPV_IMPORT_LIBRARY}"
  "${LIBMPV_RUNTIME_LIBRARY}"
)

# Always recreate staging from the verified archive to prevent stale files.
message(STATUS "Extracting ${LIBMPV}...")
file(REMOVE_RECURSE "${LIBMPV_SRC}")
file(MAKE_DIRECTORY "${LIBMPV_SRC}")

if(SEVENZ_EXECUTABLE)
  message(STATUS "Using 7zip for extraction: ${SEVENZ_EXECUTABLE}")
  execute_process(
    COMMAND "${SEVENZ_EXECUTABLE}" x -y "${LIBMPV_ARCHIVE}"
    WORKING_DIRECTORY "${LIBMPV_SRC}"
    RESULT_VARIABLE LIBMPV_EXTRACT_RESULT
    OUTPUT_VARIABLE LIBMPV_EXTRACT_OUTPUT
    ERROR_VARIABLE LIBMPV_EXTRACT_ERROR
  )
else()
  message(STATUS "7zip not found, falling back to CMake tar")
  execute_process(
    COMMAND "${CMAKE_COMMAND}" -E tar xvf "${LIBMPV_ARCHIVE}"
    WORKING_DIRECTORY "${LIBMPV_SRC}"
    RESULT_VARIABLE LIBMPV_EXTRACT_RESULT
    OUTPUT_VARIABLE LIBMPV_EXTRACT_OUTPUT
    ERROR_VARIABLE LIBMPV_EXTRACT_ERROR
  )
endif()

if(NOT LIBMPV_EXTRACT_RESULT EQUAL 0)
  file(REMOVE_RECURSE "${LIBMPV_SRC}")
  message(
    FATAL_ERROR
    "Failed to extract ${LIBMPV_ARCHIVE}:\n"
    "${LIBMPV_EXTRACT_OUTPUT}\n${LIBMPV_EXTRACT_ERROR}"
  )
endif()

foreach(LIBMPV_REQUIRED_FILE IN LISTS LIBMPV_REQUIRED_FILES)
  if(NOT EXISTS "${LIBMPV_REQUIRED_FILE}")
    file(REMOVE_RECURSE "${LIBMPV_SRC}")
    message(
      FATAL_ERROR
      "libmpv archive is missing required file: ${LIBMPV_REQUIRED_FILE}"
    )
  endif()
endforeach()

# ------------------------------------------------------------------------------

# ANGLE archive containing the pre-built shared libraries & headers.
set(ANGLE_VERSION "8078")
set(ANGLE_REVISION_SHORT "9fe55a5")

if("${FLUTTER_TARGET_PLATFORM}" STREQUAL "windows-x64")
  set(ANGLE_ARCH "x64")
  set(
    ANGLE_SHA256
    "7008390323627647db33eb2112fd4100f46b544389307886db435fe7b10e8a55"
  )
elseif("${FLUTTER_TARGET_PLATFORM}" STREQUAL "windows-arm64")
  set(ANGLE_ARCH "arm64")
  set(
    ANGLE_SHA256
    "f2a2acd39f9d989717d6b6c308230ca0f9f0f2ff4ca082f75836957c4283589b"
  )
else()
  message(
    FATAL_ERROR
    "Unsupported FLUTTER_TARGET_PLATFORM for ANGLE: "
    "${FLUTTER_TARGET_PLATFORM}. Expected windows-x64 or windows-arm64."
  )
endif()

set(ANGLE "ANGLE-${ANGLE_REVISION_SHORT}-windows-${ANGLE_ARCH}.7z")
set(
  ANGLE_URL
  "https://github.com/Carapacik/flutter-windows-ANGLE-OpenGL-ES/releases/download/v${ANGLE_VERSION}/${ANGLE}"
)

# Download location of the ANGLE archive.
set(ANGLE_ARCHIVE "${CMAKE_BINARY_DIR}/${ANGLE}")
set(ANGLE_SRC "${CMAKE_BINARY_DIR}/ANGLE")
set(ANGLE_INCLUDE_DIR "${ANGLE_SRC}/include")
set(ANGLE_LIB_DIR "${ANGLE_SRC}/lib")

download_and_verify_sha256(
  "${ANGLE_URL}"
  "${ANGLE_SHA256}"
  "${ANGLE_ARCHIVE}"
)

set(
  ANGLE_REQUIRED_FILES
  "${ANGLE_INCLUDE_DIR}/EGL/egl.h"
  "${ANGLE_INCLUDE_DIR}/GLES2/gl2.h"
  "${ANGLE_INCLUDE_DIR}/GLES3/gl3.h"
  "${ANGLE_INCLUDE_DIR}/KHR/khrplatform.h"
  "${ANGLE_LIB_DIR}/d3dcompiler_47.dll"
  "${ANGLE_LIB_DIR}/libEGL.dll"
  "${ANGLE_LIB_DIR}/libGLESv2.dll"
  "${ANGLE_LIB_DIR}/vulkan-1.dll"
  "${ANGLE_LIB_DIR}/vk_swiftshader.dll"
  "${ANGLE_LIB_DIR}/vk_swiftshader_icd.json"
  "${ANGLE_LIB_DIR}/libEGL.dll.lib"
  "${ANGLE_LIB_DIR}/libGLESv2.dll.lib"
)

# Always recreate staging from the verified archive to prevent stale files.
message(STATUS "Extracting ${ANGLE}...")
file(REMOVE_RECURSE "${ANGLE_SRC}")
file(MAKE_DIRECTORY "${ANGLE_SRC}")

if(SEVENZ_EXECUTABLE)
  message(STATUS "Using 7zip for extraction: ${SEVENZ_EXECUTABLE}")
  execute_process(
    COMMAND "${SEVENZ_EXECUTABLE}" x -y "${ANGLE_ARCHIVE}"
    WORKING_DIRECTORY "${ANGLE_SRC}"
    RESULT_VARIABLE ANGLE_EXTRACT_RESULT
    OUTPUT_VARIABLE ANGLE_EXTRACT_OUTPUT
    ERROR_VARIABLE ANGLE_EXTRACT_ERROR
  )
else()
  message(STATUS "7zip not found, falling back to CMake tar")
  execute_process(
    COMMAND "${CMAKE_COMMAND}" -E tar xvf "${ANGLE_ARCHIVE}"
    WORKING_DIRECTORY "${ANGLE_SRC}"
    RESULT_VARIABLE ANGLE_EXTRACT_RESULT
    OUTPUT_VARIABLE ANGLE_EXTRACT_OUTPUT
    ERROR_VARIABLE ANGLE_EXTRACT_ERROR
  )
endif()

if(NOT ANGLE_EXTRACT_RESULT EQUAL 0)
  file(REMOVE_RECURSE "${ANGLE_SRC}")
  message(
    FATAL_ERROR
    "Failed to extract ${ANGLE_ARCHIVE}:\n"
    "${ANGLE_EXTRACT_OUTPUT}\n${ANGLE_EXTRACT_ERROR}"
  )
endif()

file(
  REMOVE
  "${ANGLE_LIB_DIR}/zlib.dll"
  "${ANGLE_LIB_DIR}/libc++.dll"
)

# TEMPORARY: the windows-arm64 ANGLE archive is published without its DLLs
# (only headers and import libraries). Take ARM64 builds of the same ANGLE
# DLLs from Electron's official win32-arm64 release until the archive is fixed.
if("${FLUTTER_TARGET_PLATFORM}" STREQUAL "windows-arm64"
   AND NOT EXISTS "${ANGLE_LIB_DIR}/libEGL.dll")
  set(ANGLE_ARM64_DLLS_ZIP "${CMAKE_BINARY_DIR}/electron-win32-arm64.zip")
  message(STATUS "ANGLE archive has no DLLs; fetching ARM64 ones from Electron...")
  file(
    DOWNLOAD
    "https://github.com/electron/electron/releases/download/v33.2.0/electron-v33.2.0-win32-arm64.zip"
    "${ANGLE_ARM64_DLLS_ZIP}"
    EXPECTED_HASH SHA256=8b275a19cadfdb4b65f3f2a5214592125300c336210e02a674e652b8401f4b36
    TLS_VERIFY ON
  )
  file(
    ARCHIVE_EXTRACT
    INPUT "${ANGLE_ARM64_DLLS_ZIP}"
    DESTINATION "${ANGLE_LIB_DIR}"
    PATTERNS
      libEGL.dll
      libGLESv2.dll
      vulkan-1.dll
      vk_swiftshader.dll
      d3dcompiler_47.dll
  )
  file(REMOVE "${ANGLE_ARM64_DLLS_ZIP}")
endif()

foreach(ANGLE_REQUIRED_FILE IN LISTS ANGLE_REQUIRED_FILES)
  if(NOT EXISTS "${ANGLE_REQUIRED_FILE}")
    file(REMOVE_RECURSE "${ANGLE_SRC}")
    message(
      FATAL_ERROR
      "ANGLE archive is missing required file: ${ANGLE_REQUIRED_FILE}"
    )
  endif()
endforeach()

# ------------------------------------------------------------------------------
set(PLUGIN_NAME "media_kit_libs_windows_video_plugin")

add_library(
  ${PLUGIN_NAME} SHARED
  "include/media_kit_libs_windows_video/media_kit_libs_windows_video_plugin_c_api.h"
  "media_kit_libs_windows_video_plugin_c_api.cpp"
)

apply_standard_settings(${PLUGIN_NAME})

set_target_properties(
  ${PLUGIN_NAME}
  PROPERTIES
  CXX_VISIBILITY_PRESET
  hidden
)
target_compile_definitions(
  ${PLUGIN_NAME}
  PRIVATE
  FLUTTER_PLUGIN_IMPL
)

target_include_directories(
  ${PLUGIN_NAME} INTERFACE
  "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
target_link_libraries(
  ${PLUGIN_NAME}
  PRIVATE
  flutter
  flutter_wrapper_plugin
)

set(
  media_kit_libs_windows_video_bundled_libraries
  "${LIBMPV_RUNTIME_LIBRARY}"
  "${ANGLE_LIB_DIR}/d3dcompiler_47.dll"
  "${ANGLE_LIB_DIR}/libEGL.dll"
  "${ANGLE_LIB_DIR}/libGLESv2.dll"
  "${ANGLE_LIB_DIR}/vulkan-1.dll"
  "${ANGLE_LIB_DIR}/vk_swiftshader.dll"
  "${ANGLE_LIB_DIR}/vk_swiftshader_icd.json"
  PARENT_SCOPE
)
