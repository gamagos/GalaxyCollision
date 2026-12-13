# (C) Sebastian Fiault 2026

cmake_minimum_required (VERSION 4.2.3)
project(GalaxyCollision
HOMEPAGE_URL "https://github.com/gamagos/GalaxyCollision" 
VERSION 0.4
DESCRIPTION "A physics simulation of two galaxies colliding"
LANGUAGES C
)
set(CMAKE_C_STANDARD 23)
add_compile_definitions(GAMAGOS_BUILD_ROOT_DIR="${CMAKE_BINARY_DIR}/")

# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
#
# Custom CMake stuff used in this project to 
# streamline things
#
# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

# ==========================================================
# Custom message() function to make CMake output
# prettier and more readable
# ==========================================================
set(CustomMessagePrefix "++ ")
function(gamagos_message message)
set(processedMessage "")
string(CONCAT processedMessage CustomMessagePrefix message)
message(${processedMessage})
endfunction(gamagos_message)

# =======================================
# Other useful custom variables
# =======================================

set(InfoTag "[INFO] ")
set(DebugTag "[DEBUG] ")
set(WarningTag "[WARNING] ")
set(ErrorTag "[ERROR] ")

gamagos_message("${WarningTag}This project must be built for x86_64 for debugging with GPU debugging software to work!") #TODO make my custom messages start with "++ " so they fit better with standard cmake output while still being distinguishable
gamagos_message("${InfoTag}Using CMake Version: ${CMAKE_VERSION}")
add_subdirectory("Main")

# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
#
# Config of specific options depending on OS, architectures and compilers
#
# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

# /////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
#
# IMPORTANT: Release builds should always build static libraries and use static linking!
#            Debug builds should use however use dynamic linking to support the use of address sanitizers!
#
# OTHER: It is preferred, that you build the project with clang though you can use other compilers if you'd like
#
# ///////////////////////////////////////////////////////////////////////////////////////////////////////////////////// #TODO add these types of comments to sys as well

# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
#
# Set compilation and linking options for GCC, Clang
# and MSVC depending on compiler and build type
#
# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
if (CMAKE_C_COMPILER_ID MATCHES "GCC|Clang")
	# ===============================
	# Common options
	# ===============================
	add_compile_options(-Wall)
	add_link_options(-Wall)

	# ===============================
	# Options for Debug mode
	# ===============================
	if (CMAKE_BUILD_TYPE MATCHES "Debug")
		gamagos_message("${InfoTag}BUILDING DEBUG MODE")
		# --------------------------------------------------------
		# Address sanitization for easier debugging of memory bugs
		# --------------------------------------------------------
		add_compile_options(-g -fno-omit-frame-pointer -fno-optimize-sibling-calls -fsanitize=address)
		add_link_options(-g -fno-omit-frame-pointer -fno-optimize-sibling-calls -fsanitize=address)
	endif()

	# ===============================
	# Options for Release mode
	# ===============================
	if (CMAKE_BUILD_TYPE MATCHES "Release")
		gamagos_message("${InfoTag}BUILDING Release MODE")
		add_compile_options(-O3 -static)
		add_link_options(-O3 -static)
	endif()
elseif(CMAKE_C_COMPILER_ID MATCHES "MSVC")
	# ===============================
	# Options for Debug mode
	# ===============================
	if (CMAKE_BUILD_TYPE MATCHES "Debug") 
		add_compile_options(/fsanitize=address /fsanitize=kernel-address /fsanitize=fuzzer /fsanitize-address-use-after-return)
		add_link_options(/Debug:FULL /INCREMENTAL:NO) # Add debug symbols to the binaries and disable incremental linking, as it is incompatible with the msvc address sanitizer
		# Add the clang asan dll file to the build dir, because msvc does not automatically include that asan dll file, that is required for address sanitization with msvc
		set(CLANG_DLL_DIR "${CMAKE_SOURCE_DIR}/Main/Libraries/DebuggingLibraries/Windows/clang_ASAN_dlls")
		set(CLANG_DLL_DIR_IN_BUILD_DIR "${CMAKE_BINARY_DIR}/Main/Source/${CMAKE_BUILD_TYPE}")
		add_custom_target(clang_ASAN_dll
			COMMAND
				"${CMAKE_COMMAND}" -E copy_directory "${CLANG_DLL_DIR}" "${CLANG_DLL_DIR_IN_BUILD_DIR}"
		)
		add_dependencies(GalaxyCollision clang_ASAN_dll)
	endif() #TODO add more debug and warning flags if building for debug

	# ===============================
	# Options for Release mode
	# ===============================
	if (CMAKE_BUILD_TYPE MATCHES "Release")
		set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded") # This makes msvc build static libraries
	endif()
else()
	gamagos_message("${WarningTag}Unknown compiler. Flags could not be applied, this may cause errors") #TODO make variable for tags
endif()

# Copy shader files into build dir and add them as a dependency
set(RESOURCE_DIR "${CMAKE_SOURCE_DIR}/Main/Resources")
set(RESOURCE_DIR_IN_BUILD_DIR "${CMAKE_BINARY_DIR}/Main/Resources")
add_custom_target(shaders
	COMMAND
		"${CMAKE_COMMAND}" -E copy_directory "${RESOURCE_DIR}" "${RESOURCE_DIR_IN_BUILD_DIR}"
)
add_dependencies(GalaxyCollision shaders) #? left off adding all unknown cmake commands in here to sys, adding all unknown msvc flags to sys, adding the stuff from tor to sys

enable_testing()
#TODO: Add tests
