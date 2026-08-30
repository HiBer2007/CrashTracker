cmake_minimum_required(VERSION 3.20)
project(CrashTracker VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

# ============================================================
# 版本资源: 为 EXE 写入 VERSIONINFO (描述、版本、产品名等)
# 用法: ct_add_version_info(<target> "<FileDescription>" "<ProductName>")
# (独立仓库自包含实现, 与主工程 nsum_add_version_info 同名逻辑, 函数名独立避免冲突)
# ============================================================
set(CT_VERSION_TEMPLATE "${CMAKE_CURRENT_SOURCE_DIR}/resources/version.rc.in")

function(ct_add_version_info target desc product)
    if(NOT TARGET ${target})
        return()
    endif()
    get_target_property(_ct_type ${target} TYPE)
    if(_ct_type STREQUAL "EXECUTABLE")
        set(_ct_filetype "VFT_APP")
        set(_ct_original "${target}.exe")
    else()
        set(_ct_filetype "VFT_DLL")
        set(_ct_original "${target}.dll")
    endif()

    set(_ct_rc "${CMAKE_CURRENT_BINARY_DIR}/version_${target}.rc")
    file(READ "${CT_VERSION_TEMPLATE}" _ct_content)
    string(REPLACE "@NSUM_VER_MAJOR@" "${PROJECT_VERSION_MAJOR}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_VER_MINOR@" "${PROJECT_VERSION_MINOR}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_VER_PATCH@" "${PROJECT_VERSION_PATCH}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_VERSION@" "${PROJECT_VERSION}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_DESC@" "${desc}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_PRODUCT@" "${product}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_INTERNAL@" "${target}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_ORIGINAL@" "${_ct_original}" _ct_content "${_ct_content}")
    string(REPLACE "@NSUM_FILETYPE@" "${_ct_filetype}" _ct_content "${_ct_content}")
    set(_ct_utf8bom "")
    string(ASCII 239 187 191 _ct_utf8bom)
    file(WRITE "${_ct_rc}" "${_ct_utf8bom}${_ct_content}")
    target_sources(${target} PRIVATE "${_ct_rc}")
endfunction()

find_package(Qt6 REQUIRED COMPONENTS Core Widgets)

add_executable(CrashTracker WIN32
    src/main.cpp
    src/crash_window.cpp
    src/app.rc
)
target_include_directories(CrashTracker PRIVATE src)
target_link_libraries(CrashTracker PRIVATE Qt6::Core Qt6::Widgets dbghelp)

ct_add_version_info(CrashTracker
    "HiBer2007系列软件通用崩溃追踪工具"
    "CrashTracker")