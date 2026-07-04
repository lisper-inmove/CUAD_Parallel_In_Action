cmake_minimum_required(VERSION 3.18)
project(CUDA-Programs-tests LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CUDA_STANDARD 20)
set(CMAKE_CUDA_STANDARD_REQUIRED ON)
set(CMAKE_CUDA_ARCHITECTURES "120")
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Include directories
set(CX_ROOT ${CMAKE_SOURCE_DIR}/../include)

# CUDA & OpenMP
find_package(CUDAToolkit REQUIRED)
find_package(OpenMP)

# CCCL (CUDA C++ Core Library) — CUDA 13.0 moved thrust to cccl/
set(CUDA_CCCL_INC "${CUDAToolkit_INCLUDE_DIRS}/cccl")

# CUDA 测试文件（*_cuda.cc）标记为 CUDA 源文件
file(GLOB CUDA_SRCS CONFIGURE_DEPENDS *_cuda.cc)
set_source_files_properties(${CUDA_SRCS} PROPERTIES LANGUAGE CUDA)

# auto-discover all .cc files, each compiles to its own executable
file(GLOB test_sources *.cc)
foreach(src ${test_sources})
    get_filename_component(name ${src} NAME_WE)
    add_executable(${name} ${src})
    target_include_directories(${name} PRIVATE
        ${CX_ROOT}
        ${CUDAToolkit_INCLUDE_DIRS}
        ${CUDA_CCCL_INC}
    )
    target_link_libraries(${name} PRIVATE CUDA::cudart)
    if(OpenMP_FOUND)
        target_link_libraries(${name} PRIVATE OpenMP::OpenMP_CXX)
    endif()
endforeach()

# copy compile_commands.json to source dir for LSP
add_custom_target(copy_compile_commands ALL
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        ${CMAKE_BINARY_DIR}/compile_commands.json
        ${CMAKE_SOURCE_DIR}/compile_commands.json
    DEPENDS ${test_sources}
    COMMENT "Copying compile_commands.json to source directory"
)
