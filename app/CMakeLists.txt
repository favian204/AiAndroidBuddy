cmake_minimum_required(VERSION 3.22)
project(pocketpet_native)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(MNN_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/mnn")
set(MNN_LIB_DIR "${MNN_ROOT}/libs/${ANDROID_ABI}")

add_library(MNN SHARED IMPORTED)
set_target_properties(MNN PROPERTIES
    IMPORTED_LOCATION "${MNN_LIB_DIR}/libMNN.so"
)

add_library(llm SHARED IMPORTED)
set_target_properties(llm PROPERTIES
    IMPORTED_LOCATION "${MNN_LIB_DIR}/libllm.so"
)

add_library(mnn_bridge SHARED
    src/main/jni/mnn_bridge.cpp
)

target_include_directories(mnn_bridge PRIVATE
    "${MNN_ROOT}/include"
    "${MNN_ROOT}/transformers/llm/engine/include"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/main/jni"
)

target_link_libraries(mnn_bridge
    llm
    MNN
    android
    log
)
