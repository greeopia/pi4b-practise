# ---------------------------------------------------------------------------
# main —— 可执行文件
# 由顶层 CMakeLists.txt 的 add_subdirectory(main) 引入，
# 因此这里不再调用 project()/cmake_minimum_required()，直接定义目标即可。
# ---------------------------------------------------------------------------

add_executable(gimbal
    main.cpp)

target_link_libraries(gimbal
    PRIVATE
        gimbal_core)

target_compile_options(gimbal
    PRIVATE
        $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra;-Wpedantic>)

# 模型目录（默认 <项目根>/models，可用 -DGIMBAL_MODELS_DIR=... 覆盖）
set(GIMBAL_MODELS_DIR "${PROJECT_SOURCE_DIR}/models"
    CACHE PATH "Directory containing ncnn model files")

target_compile_definitions(gimbal
    PRIVATE
        GIMBAL_MODELS_DIR="${GIMBAL_MODELS_DIR}")

# 构建后把 models/ 同步到可执行文件旁，方便直接运行调试
add_custom_command(TARGET gimbal POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory_if_different
            "${GIMBAL_MODELS_DIR}" "$<TARGET_FILE_DIR:gimbal>/models"
    COMMENT "Syncing models/ into the build directory")

install(TARGETS gimbal
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
