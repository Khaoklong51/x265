
c_srcs_arm = files(
  'arm/asm-primitives.cpp',
)
conmon_inc += include_directories('arm/')

# Add ARM assembly/intrinsic files here
a_srcs_arm = [files(
    'arm/asm.S',
    'arm/cpu-a.S',
    'arm/mc-a.S',
    'arm/sad-a.S',
    'arm/pixel-util.S',
    'arm/ssd-a.S',
    'arm/blockcopy8.S',
    'arm/ipfilter8.S',
    'arm/dct-a.S',
)]


arm_lib = [
  static_library(
    'common_arm',
    c_srcs_arm + a_srcs_arm,
    include_directories: conmon_inc,
    c_args: compile_args + ['-DENABLE_ASSEMBLY'],
    cpp_args: compile_args + ['-DENABLE_ASSEMBLY'],
    dependencies: build_dep,
)]