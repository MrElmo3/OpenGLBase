cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
project(OpenGLBase VERSION 0.0.1)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(BUILD_DIR ${CMAKE_SOURCE_DIR}/build/Assets)
set(PRIVATE_DIR ${CMAKE_SOURCE_DIR}/src/private)
set(PUBLIC_DIR ${CMAKE_SOURCE_DIR}/src/public)
set(ASSETS_SRC_DIR ${CMAKE_SOURCE_DIR}/Assets)

set(SOURCES
	src/Main.cpp
	src/glad.c
)

add_executable(
	OpenGLBase
	${SOURCES}
)

target_include_directories(OpenGLBase PUBLIC
	includes
	src/public)

add_subdirectory(libs/glfw-3.4)
target_link_libraries(OpenGLBase glfw)
find_package(OpenGL REQUIRED)
target_link_libraries(OpenGLBase OpenGL::GL)

# add_custom_target(copy_assets ALL
# 	COMMAND ${CMAKE_COMMAND} -E copy_directory
# 	"${CMAKE_SOURCE_DIR}/Assets"
# 	"$<TARGET_FILE_DIR:OpenGLBase>/Assets"
# 	COMMENT "Updating Assets folder..."
# )