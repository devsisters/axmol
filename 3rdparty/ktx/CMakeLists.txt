set(lib_name ktx)
set(target_name ${lib_name})

project(${lib_name})

set(_prebuilt_root ${CMAKE_CURRENT_LIST_DIR}/_x)

add_library(${target_name} STATIC IMPORTED GLOBAL)

set_target_properties(${target_name} PROPERTIES
  INTERFACE_INCLUDE_DIRECTORIES "${_prebuilt_root}/include"
)

if(APPLE)
  set_target_properties(${target_name} PROPERTIES
    IMPORTED_LOCATION "${_prebuilt_root}/lib/${lib_name}.xcframework"
  )
else()
  set_target_properties(${target_name} PROPERTIES
    IMPORTED_LOCATION "${_prebuilt_root}/lib/${PLATFORM_NAME}/${ARCH_ALIAS}/lib${lib_name}.a"
  )
endif()
