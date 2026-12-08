cmake_minimum_required(VERSION 3.14)

project(imgui-cocos)

add_library(${PROJECT_NAME} INTERFACE)

set_target_properties(${PROJECT_NAME} PROPERTIES CXX_VISIBILITY_PRESET hidden)

target_sources(${PROJECT_NAME} INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/backend.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/hooks.cpp
)

target_include_directories(${PROJECT_NAME} INTERFACE include)

option(HAS_IMGUI "If imgui is already provided externally" OFF)
set(IMGUI_VERSION "v1.93.0" CACHE STRING "What imgui version to download and use")
option(IMGUI_HOOK_EARLY "Hook swapBuffers early, as to show imgui under mod menus. Disable this if you're a mod menu" ON)
option(IMGUI_ILL_HANDLE_TOUCHES "You'll handle touches" OFF)

if (IMGUI_HOOK_EARLY)
    target_compile_definitions(${PROJECT_NAME} INTERFACE IMGUI_COCOS_HOOK_EARLY=1)
endif()

if (IMGUI_ILL_HANDLE_TOUCHES)
    target_compile_definitions(${PROJECT_NAME} INTERFACE IMGUI_ILL_HANDLE_TOUCHES=1)
endif()

set(IMGUI_COCOS_USE_FREETYPE ON)
if (CMAKE_SYSTEM_NAME MATCHES "^(Darwin|iOS)$") # evil apple
    set(IMGUI_COCOS_USE_FREETYPE OFF)
endif()

if (IMGUI_COCOS_USE_FREETYPE)
    set(FT_DISABLE_VERSIONING ON CACHE BOOL "" FORCE)
    target_compile_definitions(${PROJECT_NAME} INTERFACE IMGUI_ENABLE_FREETYPE)
endif()
target_compile_definitions(${PROJECT_NAME} INTERFACE
    IMGUI_USE_STB_SPRINTF
    IMGUI_STB_SPRINTF_FILENAME="stb_sprintf.h"
)

if (NOT HAS_IMGUI)
    if (NOT COMMAND CPMAddPackage)
        include(cmake/CPM.cmake)
    endif()

    CPMAddPackage("gh:ocornut/imgui#${IMGUI_VERSION}")

     CPMAddPackage(
        NAME stb_sprintf
        GITHUB_REPOSITORY nothings/stb_sprintf
        GIT_TAG d9d1bb3
    )

    target_include_directories(${PROJECT_NAME} INTERFACE
        ${imgui_SOURCE_DIR}
        ${stb_sprintf_SOURCE_DIR}
    )

    target_link_libraries(${PROJECT_NAME} INTERFACE freetype)

    target_include_directories(${PROJECT_NAME} INTERFACE ${imgui_SOURCE_DIR})

    target_sources(${PROJECT_NAME} INTERFACE
        ${imgui_SOURCE_DIR}/imgui.cpp
        ${imgui_SOURCE_DIR}/imgui_widgets.cpp
        ${imgui_SOURCE_DIR}/imgui_tables.cpp
        ${imgui_SOURCE_DIR}/imgui_draw.cpp
        ${imgui_SOURCE_DIR}/imgui_demo.cpp
        ${imgui_SOURCE_DIR}/misc/cpp/imgui_stdlib.cpp
    )

    if (IMGUI_COCOS_USE_FREETYPE)
        CPMAddPackage(
            NAME freetype
            GITHUB_REPOSITORY freetype/freetype
            GIT_TAG VER-2-15-0
        )

        target_link_libraries(${PROJECT_NAME} INTERFACE freetype)
        target_sources(${PROJECT_NAME} INTERFACE
            ${imgui_SOURCE_DIR}/misc/freetype/imgui_freetype.cpp
        )
    endif()
endif()

if (PROJECT_IS_TOP_LEVEL)
    add_subdirectory(test)
endif()