cmake_minimum_required(VERSION 3.2.0)

if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
  if(DEFINED ENV{VITASDK})
    set(CMAKE_TOOLCHAIN_FILE "$ENV{VITASDK}/share/vita.toolchain.cmake" CACHE PATH "toolchain file")
  else()
    message(FATAL_ERROR "Please define VITASDK to point to your SDK path!")
  endif()
endif()

include("$ENV{VITASDK}/share/vita.cmake" REQUIRED)

project(8BitVita-Arcade)

# NOTE: set AFTER project() -- the Vita toolchain resets CMAKE_C_FLAGS at
# project() time, so add_compile_options() is used instead.
add_compile_options(-std=gnu11 -Wall -Wno-unknown-pragmas -O3 -Wno-unused-function -Wno-unused-variable)

add_executable(${PROJECT_NAME}
  src/bluetooth.c
)

set_target_properties(${PROJECT_NAME}
	PROPERTIES LINK_FLAGS "-nostdlib"
	COMPILE_FLAGS "-D__VITA_KERNEL__"
)

target_link_libraries(${PROJECT_NAME}
  gcc
  taihenForKernel_stub
  SceSysclibForDriver_stub
  SceSysmemForDriver_stub
  SceThreadmgrForDriver_stub
  SceIofilemgrForDriver_stub
  taihenModuleUtils_stub
  SceBtForDriver_stub
  SceDebugForDriver_stub 
  SceKernelSuspendForDriver_stub
  SceCtrlForDriver_stub
  SceSblAIMgrForDriver_stub
)

vita_create_stubs(stubs ${PROJECT_NAME} ${PROJECT_NAME}.yml KERNEL)

vita_create_self(${PROJECT_NAME}.skprx ${PROJECT_NAME} CONFIG ${PROJECT_NAME}.yml UNSAFE)
