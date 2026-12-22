cmake_minimum_required(VERSION 3.16...3.27)
project(organs)

find_package(Geant4 REQUIRED ui_all vis_all)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Every .cc in src/ and .hh in include/ is picked up automatically
file(GLOB sources CONFIGURE_DEPENDS ${PROJECT_SOURCE_DIR}/src/*.cc)
file(GLOB headers CONFIGURE_DEPENDS ${PROJECT_SOURCE_DIR}/include/*.hh)

add_executable(organs organs.cc ${sources} ${headers})
target_include_directories(organs PRIVATE include)
target_link_libraries(organs PRIVATE ${Geant4_LIBRARIES})

# build/macros points to the real macros folder, so .mac edits work without rebuilding
file(CREATE_LINK ${PROJECT_SOURCE_DIR}/macros ${PROJECT_BINARY_DIR}/macros SYMBOLIC)
