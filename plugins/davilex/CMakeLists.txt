cmake_minimum_required(VERSION 3.19)

project(example-plugin)

include(GNUInstallDirs)

# Check if the plugin is built externally
if(PROJECT_IS_TOP_LEVEL)
  find_package(f3d REQUIRED COMPONENTS pluginsdk)
else()
  include(f3dPlugin)
endif()

f3d_plugin_init()

f3d_plugin_declare_reader(
  NAME "DavilexReader"
  EXTENSIONS "d3d"             # set the extensions the reader can support
  MIMETYPES "application/octet-stream" # set the mimetypes the reader can support
  VTK_READER vtkF3DDavilexReader       # set the name of the VTK reader class you have created
  FORMAT_DESCRIPTION "Davilex model"  # set the proper name of the file format
)

f3d_plugin_build(
  NAME "davilex"
  VERSION 1.0
  DESCRIPTION "Read d3d files from Davilex games"
  CONFIGURATION_DIRS "${CMAKE_CURRENT_SOURCE_DIR}/configs/config.d" "${CMAKE_CURRENT_SOURCE_DIR}/configs/thumbnail.d"
  FREEDESKTOP
)