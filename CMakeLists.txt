cmake_minimum_required( VERSION 3.23 )
project( dbs
  VERSION 0.3.0
  DESCRIPTION "An electronic budgeting system that emulates the envelope budgeting method."
  HOMEPAGE_URL "https://github.com/tjdwill/dbs"
  LANGUAGES CXX
)
enable_testing()

# Register CMakeModules directory to access this project's modules.
list( APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/CMakeModules )

option( DBS_BUILD_TUTORIALS "Build the components in the tutorialSpace directory" OFF )
if( DBS_BUILD_TUTORIALS )
  add_subdirectory( tutorialSpace )
endif()

add_library( dbsCompilationConfigs INTERFACE )
target_compile_features( dbsCompilationConfigs INTERFACE cxx_std_23 )
if( MSVC )
  target_compile_options( dbsCompilationConfigs INTERFACE /W4 )
else()
  target_compile_options( dbsCompilationConfigs INTERFACE -Wall -Wextra -Wpedantic )
endif()

add_subdirectory( src )

set( copied_compilation_database ${PROJECT_SOURCE_DIR}/compile_commands.json )
if( CMAKE_HOST_UNIX )
  # Create a symbolic link to point to the correct compile_commands.json directory
  execute_process(
    COMMAND       rm ${copied_compilation_database}
    ERROR_FILE    /dev/null
  )
  execute_process( COMMAND ln -s ${PROJECT_BINARY_DIR}/compile_commands.json ${copied_compilation_database} )
elseif( CMAKE_HOST_WIN32 )
  # Copy the compile_commands.json file anytime CMake reconfigures. One way to
  # detect this is to detect if CMake-related files change.
  
  set( copied_compilation_database ${PROJECT_SOURCE_DIR}/compile_commands.json )
  file( GLOB command_dependencies 
    "CMakeLists.txt"
    "src/CMakeLists.txt"
    "src/**/CMakeLists.txt" 
    "tutorialSpace/CMakeLists.txt" 
    "CMakeModules/*.cmake"
    "src/**/*.cmake"
  )
  add_custom_command( OUTPUT ${copied_compilation_database}
    VERBATIM
    COMMENT "Copying compilation database."
    COMMAND powershell "Copy-Item -Path ${PROJECT_BINARY_DIR}/compile_commands.json -Destination ${copied_compilation_database}"
    DEPENDS
      ${command_dependencies}
  )

  # Create a custom target that depends on the generated file. This target is
  # then added as a dependency of this project's main target, forcing the file
  # generation before the main target is built.
  add_custom_target( CopyCompilationDatabase DEPENDS ${copied_compilation_database} )
  add_dependencies( dbs CopyCompilationDatabase )
else ()
endif()

install( FILES LICENSE.txt
  TYPE DATA
)
