cmake_minimum_required(VERSION 3.21)
project(vma LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

FetchContent_Declare(
    VulkanHeaders
    GIT_REPOSITORY https://github.com/KhronosGroup/Vulkan-Headers.git
    GIT_TAG v1.4.335
)
FetchContent_MakeAvailable(VulkanHeaders)

FetchContent_Declare(
    VMA
    GIT_REPOSITORY https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator.git
    GIT_TAG        e722e57c891a8fbe3cc73ca56c19dd76be242759
)
FetchContent_MakeAvailable(VMA)
add_library(vma SHARED
    vma_c_api.cpp
)

target_include_directories(vma
    PUBLIC
        ${vma_SOURCE_DIR}/include
        ${vulkanheaders_SOURCE_DIR}/include
)

if (WIN32)
    # Export symbols when building the DLL
    set(VMA_CALL_PRE "__declspec(dllexport)")
	set(VMA_CALL_POST "__cdecl")
else()
    # Visibility for ELF / Mach-O
    set(VMA_CALL_PRE "__attribute__((visibility(\"default\")))")
	set(VMA_CALL_POST "")
endif()


target_compile_definitions(vma
    PRIVATE
        VMA_STATIC_VULKAN_FUNCTIONS=0
        VMA_DYNAMIC_VULKAN_FUNCTIONS=1
		VMA_CALL_PRE=${VMA_CALL_PRE}
		VMA_CALL_POST=${VMA_CALL_POST}
        VMA_ENABLE_VULKAN_1_1
        VMA_ENABLE_VULKAN_1_2
        VMA_ENABLE_VULKAN_1_3
        VMA_ENABLE_VULKAN_1_4
)

set_target_properties(vma PROPERTIES
    C_VISIBILITY_PRESET hidden
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN YES
)
