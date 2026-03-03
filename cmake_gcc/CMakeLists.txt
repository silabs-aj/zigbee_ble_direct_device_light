# Define minimal required version of CMake.
cmake_minimum_required(VERSION "3.25")

# Project definition
project(
	zigbee_ble_direct_device_light
	VERSION 1.0
	LANGUAGES C CXX ASM
)

# Include the definition of the slc_zigbee_ble_direct_device_light target,
# which contains the content of the SLC project
include(zigbee_ble_direct_device_light.cmake)

add_executable(zigbee_ble_direct_device_light
    # Add additional sources here
)

target_include_directories(zigbee_ble_direct_device_light PUBLIC
    # Add additional include paths here
)

target_compile_definitions(zigbee_ble_direct_device_light PUBLIC
    # Add additional macros here
)

target_compile_options(zigbee_ble_direct_device_light PUBLIC
    # Set additional compiler flags here
)

target_link_options(zigbee_ble_direct_device_light PUBLIC
    # Set additional linker flags here
)

# Link with the content defined in the SLC project
target_link_libraries(zigbee_ble_direct_device_light PRIVATE
    slc
)

# Include managed project content if available
include(zigbee_ble_direct_device_light_project.cmake OPTIONAL RESULT_VARIABLE managed_project)
if(managed_project)
    message(STATUS "Using managed project content from ${managed_project}")
endif()

# Force the gcc linker command
set_target_properties(zigbee_ble_direct_device_light PROPERTIES LINKER_LANGUAGE C)

# Create .bin, .hex and .s37 artifacts after building the project
add_custom_command(TARGET zigbee_ble_direct_device_light
    POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} ${OBJCOPY_SREC_CMD} "$<TARGET_FILE:zigbee_ble_direct_device_light>" "$<TARGET_FILE_DIR:zigbee_ble_direct_device_light>/$<TARGET_FILE_BASE_NAME:zigbee_ble_direct_device_light>.s37"
    COMMAND ${CMAKE_OBJCOPY} ${OBJCOPY_IHEX_CMD} "$<TARGET_FILE:zigbee_ble_direct_device_light>" "$<TARGET_FILE_DIR:zigbee_ble_direct_device_light>/$<TARGET_FILE_BASE_NAME:zigbee_ble_direct_device_light>.hex"
    COMMAND ${CMAKE_OBJCOPY} ${OBJCOPY_BIN_CMD}  "$<TARGET_FILE:zigbee_ble_direct_device_light>" "$<TARGET_FILE_DIR:zigbee_ble_direct_device_light>/$<TARGET_FILE_BASE_NAME:zigbee_ble_direct_device_light>.bin" 
)

# Run post-build pipeline to perform additional post-processing
if(post_build_command)
add_custom_command(TARGET zigbee_ble_direct_device_light
    POST_BUILD
    WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}/..
    COMMAND ${post_build_command}
)
endif()