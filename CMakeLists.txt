cmake_minimum_required(VERSION 3.21)
project(vma LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

FetchContent_Declare(
    VMA
    GIT_REPOSITORY https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator.git
    GIT_TAG v3.1.0
)
FetchContent_MakeAvailable(VMA)

add_library(vma SHARED
    vma_c_api.cpp
)

target_include_directories(vma
    PUBLIC
        ${vma_SOURCE_DIR}/include
)

find_package(Vulkan REQUIRED COMPONENTS Headers)

target_link_libraries(vma
    PRIVATE Vulkan::Headers
)


target_compile_definitions(vma
    PRIVATE
        VMA_IMPLEMENTATION
        VMA_STATIC_VULKAN_FUNCTIONS=0
        VMA_DYNAMIC_VULKAN_FUNCTIONS=1
        VMA_ENABLE_VULKAN_1_1
        VMA_ENABLE_VULKAN_1_2
        VMA_ENABLE_VULKAN_1_3
		VMA_ENABLE_VULKAN_1_4
)

if (WIN32)
    target_compile_definitions(vma PRIVATE VMA_DLL_EXPORT)
endif()

set_target_properties(vma PROPERTIES
    OUTPUT_NAME "vma"
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN YES
)
