project(
  'x265',
  ['cpp', 'c'],
  version: '4.4.0',
  default_options: [
    'cpp_std=c++17',
    'c_std=c17',
    'b_lto=true',
    'optimization=3',
    'warning_level=2',
  ],
)

cpp = meson.get_compiler('cpp')
#host_system = host_machine.system()
#host_cpu = host_machine.cpu_family()
target_system = target_machine.system()
target_cpu = target_machine.cpu_family()

git = find_program('git', required: false)
x265_version = meson.project_version()

if git.found()
  tag = run_command(git, 'describe', '--tags', '--abbrev=0', check: false)
  if tag.returncode() == 0
    tag_name = tag.stdout().strip()

    count = run_command(git, 'rev-list', tag_name + '..HEAD', '--count', check: false).stdout().strip()

    hash = run_command(git, 'rev-parse', '--short', 'HEAD', check: false).stdout().strip()

    x265_version = tag_name + '+' + count + '-' + hash
  endif
endif

add_project_arguments(
  '-DX265_VERSION=' + x265_version,
  language: 'cpp',
)

# X265_BUILD must be incremented each time the public API is changed
x265_build = 224
add_project_arguments('-Dx265_build=' + x265_build.to_string(), language: 'cpp')


config = configuration_data()

config.set('X265_BUILD', x265_build)
config.set('ENABLE_ALPHA', 0)
config.set('ENABLE_MULTIVIEW', 0)
config.set('ENABLE_SCC_EXT', 0)

x265_config_h = configure_file(
  input: 'x265_config.h.in',
  output: 'x265_config.h',
  configuration: config,
)

install_data(
  x265_config_h,
  install_dir: get_option('includedir'),
)

x64_family = ['x86_64', 'aarch64', 'ppc64', 'ppc64le', 'riscv64', 'loongarch64', 's390x']

if ['x86', 'x86_64'].contains(target_cpu)
  message('Detected x86 target processor')
  add_project_arguments('-DX265_ARCH_X86', language: 'cpp')
  if target_cpu == 'x86_64'
    message('Detected x86_64 target processor')
    add_project_arguments('-DX86_64', language: 'cpp')
  endif
elif ['ppc', 'ppc64'].contains(target_cpu)
  message('Detected POWER target processor')
  add_project_arguments('-DX265_ARCH_POWER', language: 'cpp')
  if target_cpu == 'ppc64'
    message('Detected POWER PPC64 target processor')
    add_project_arguments('-DPPC64', language: 'cpp')
  endif
elif target_cpu == 'arm'
  message('Detected ARM target processor')
  add_project_arguments('-DX265_ARCH_ARM', '-DHAVE_ARMV6', language: 'cpp')
elif target_cpu == 'aarch64'
  message('Detected ARM64 target processor')
  add_project_arguments('-DX265_ARCH_ARM64', language: 'cpp')
  aarch64_neon_flag = ['-march=armv8-a']
  aarch64_neon_dotprog_flag = ['-march=armv8.2-a+dotprod']
  aarch64_neon_i8mm_flag = ['-march=armv8.2-a+dotprod+i8mm']
  aarch64_sve_flag = ['-march=armv8.2-a+dotprod+i8mm+sve']
  aarch64_sve2_flag = ['-march=armv9-a+i8mm+sve2']
  aarch64_sve2_bitperm_flag = ['-march=armv9-a+i8mm+sve2-bitperm']
elif target_cpu == 'riscv64'
  message('Detected RISCV64 target processor')
  add_project_arguments('-DX265_ARCH_RISCV64', language: 'cpp')
  riscv64_intrinsic_flag = ['-march=rv64gcv']
elif target_cpu == 'loongarch64'
  message('Detected LOONGARCH64 target processor')
  add_project_arguments('-DLOONGARCH64', '-DX265_ARCH_LOONGARCH64', language: 'cpp')
endif

if get_option('enable_coopslice_false_sharing_reduction')
  add_project_arguments('-DX265_ENABLE_COOPSLICE_FALSE_SHARING_REDUCTION', language: 'cpp')
endif

if (target_cpu in x64_family and get_option('enable_cet')) or (target_system == 'openbsd')
  add_project_arguments('-DENABLE_CET', language: 'cpp')
endif

build_dep = []

build_dep += dependency('threads')

unix_system = ['cygwin', 'darwin', 'linux']

if unix_system.contains(target_system)
  build_dep += dependency('rt', required: false)
  build_dep += dependency('dl', required: false)
  build_dep += dependency('numa', required: get_option('enable_libnuma'))
  if get_option('no_atomics')
    add_project_arguments('-DNO_ATOMICS', language: 'cpp')
  endif
  if get_option('enable_vmaf')
    build_dep += dependency('vmaf')
    add_project_arguments('-DENABLE_LIBVMAF', language: 'cpp')
  endif
endif

if target_system == 'darwin'
  add_project_arguments('-DMACOS', language: 'cpp')
endif

include = [include_directories('common', 'encoder')]
msvc_compiler = ['clang-cl', 'intel-cl', 'intel-llvm-cl', 'msvc']


if msvc_compiler.contains(cpp.get_id())
  supported_args = cpp.get_supported_arguments(
    [
      '/Ob2',
      '/MP',
    ],
  )
  add_project_arguments(supported_args, language: 'cpp')
  # disable Microsofts suggestions for proprietary secure APIs
  add_project_arguments('/D_CRT_SECURE_NO_WARNINGS', language: 'cpp')
  if cpp.version().version_compare('<19.14') and cpp.get_id() == 'msvc'
    error(
      'Visual Studio 2017 15.7 (MSVC 19.14) or newer is required to build x265 with C++17',
    )
  endif
  if not cpp.has_header('stdint.h')
    include += include_directories('compat/msvc')
  endif
endif

if cpp.has_header('inttypes.h')
  add_project_arguments('-DHAVE_INT_TYPES_H', language: 'cpp')
endif

gcc_family = ['intel', 'gcc', 'clang', 'xc32-gcc']

if gcc_family.contains(cpp.get_id())
  add_project_arguments('-Wshadow', language: 'cpp')
  add_project_arguments('-D__STDC_LIMIT_MACROS', language: 'cpp')
  if cpp.get_id() == 'gcc'
    add_project_arguments('-Wno-class-memaccess', language: 'cpp')
  endif
  # if target_cpu == ' arm' and meson.is_cross_build()
  #   add_project_arguments(
  #     '-march=armv6 -mfloat-abi=soft -mfpu=vfp -marm -fPIC',
  #     language: 'cpp'
  #   )
  # elif target_cpu == ' arm'
  #   build_dep += dependency('Neon')
  #   if cpp.compiles('''
  #   #include <arm_neon.h>
  #   int main(void) {
  #     uint8x8_t v = vdup_n_u8(0);
  #     return vget_lane_u8(v, 0);
  #   }
  #   ''')
  #     add_project_arguments(
  #       '-mcpu=native -mfloat-abi=hard -mfpu=neon -marm',
  #       language: 'cpp'
  #     )
  #     add_project_arguments(
  #       '-DHAVE_NEON',
  #       language: 'cpp'
  #     )
  #   else
  #     add_project_arguments(
  #       '-mcpu=native -mfloat-abi=hard -mfpu=vfp -marm',
  #       language: 'cpp'
  #     )
  #   endif
  # endif
  # if target_cpu == 'aarch64'

endif

if cpp.has_header_symbol('sys/auxv.h', 'getauxval')
  add_project_arguments('-DHAVE_GETAUXVAL', language: 'cpp')
endif

if cpp.has_header_symbol('sys/auxv.h', 'elf_aux_info')
  add_project_arguments('-DHAVE_ELF_AUX_INFO', language: 'cpp')
endif

if get_option('checked_build')
  add_project_arguments('-DCHECKED_BUILD', language: 'cpp')
endif

is_win32 = ['windows', 'cygwin'].contains(target_system)

if is_win32 and get_option('winxp_support')
  # force use of workarounds for CONDITION_VARIABLE and atomic
  # intrinsics introduced after XP
  add_project_arguments(
    '-D_WIN32_WINNT=_WIN32_WINNT_WINXP',
    '-D_WIN32_WINNT_WIN7=0x0601',
    language: 'cpp',
  )
elif is_win32
  # default to targeting Windows 7 for the NUMA APIs
  add_project_arguments('-D_WIN32_WINNT=_WIN32_WINNT_WIN7', language: 'cpp')
endif

if get_option('enable_mlctupred')
  fs = import('fs')

  # ----- Locate ONNX Runtime --------------------------------------------
  onnx_root = get_option('onnxruntime_dir')
  if onnx_root == ''
    error(
      'ENABLE_MLCTUPRED requires ONNX Runtime (set -Donnxruntime_dir=/path or export ONNXRUNTIME_DIR)',
    )
  endif

  onnx_inc_dir = onnx_root / 'include'
  if not fs.is_dir(onnx_inc_dir)
    error('ONNX Runtime include dir not found: ' + onnx_inc_dir)
  endif
  include += [include_directories(onnx_inc_dir, is_system: true)]


  onnx_lib_dirs = [onnx_root / 'lib', onnx_root / 'lib64', onnx_root / 'bin']
  onnx_lib = cpp.find_library('onnxruntime', dirs: onnx_lib_dirs, required: true)

  message('ML CTU Pred: ONNX Runtime found')
  message('  Include: ' + onnx_inc_dir)
  message('  Library: ' + onnx_lib.name())

  add_project_arguments('-DENABLE_MLCTUPRED', language: 'cpp')
  build_dep += onnx_lib

  prefix = get_option('prefix')
  bindir = prefix / get_option('bindir')
  libdir = prefix / get_option('libdir')

  ml_model_install_full = get_option('ml_model_install_dir')
  if not fs.is_absolute(ml_model_install_full)
    ml_model_install_full = prefix / ml_model_install_full
  endif

  # Equivalent of file(RELATIVE_PATH ...)
  ml_rel_bin = fs.relative_to(ml_model_install_full, bindir)
  ml_rel_lib = fs.relative_to(ml_model_install_full, libdir)

  add_project_arguments(
    '-DX265_ML_MODEL_INSTALL_DIR="' + ml_model_install_full + '"',
    '-DX265_ML_MODEL_REL_BIN_DIR="' + ml_rel_bin + '"',
    '-DX265_ML_MODEL_REL_LIB_DIR="' + ml_rel_lib + '"',
    language: 'cpp',
  )

  # ----- Install the .onnx models ---------------------------------------
  # (a) simplest — install everything under ./models
  install_subdir(
    'models',
    install_dir: ml_model_install_full,
    strip_directory: true,
  )
  # (b) If you want to *only* pick up *.onnx (matching CMake's file(GLOB)):
  #
  #   _py = import('python').find_installation()
  #   _scan = run_command(_py, '-c',
  #     'import sys,glob;print("\\n".join(sorted(glob.glob(sys.argv[1]+"/*.onnx"))))',
  #     meson.project_source_root() / 'models', check: false)
  #   foreach _m : _scan.stdout().strip().split('\n')
  #     if _m != ''
  #       install_data(_m, install_dir: ml_model_install_full)
  #     endif
  #   endforeach

  # ----- Install ONNX Runtime DLLs on Windows ---------------------------
  if target_system == 'windows'
    _py = import('python').find_installation()
    _dlls = run_command(
      _py,
      '-c',
      'import sys,glob;print("\\n".join(sorted(glob.glob(sys.argv[1]+"/*.dll"))))',
      onnx_root / 'lib',
      check: false,
    )
    foreach _d : _dlls.stdout().strip().split('\n')
      if _d != ''
        install_data(_d, install_dir: get_option('bindir'))
      endif
    endforeach
  endif

  # ----- OpenMP (only mlctu.cpp actually uses it) -----------------------
  # Set `openmp_dep` and use it on the mlctu.cpp source in encoder/meson.build:
  #     mlctu_args = ['-fopenmp']  # or use openmp_dep as a dependency
  openmp_dep = dependency('openmp', required: true)
endif

supported_args = cpp.get_supported_arguments(
  [
    '-Wno-strict-overflow',
    '-Wno-narrowing',
    '-Wno-array-bounds',
    '-ffast-math',
    '-mstackrealign',
    '-fno-exceptions',
  ],
)

add_project_arguments(supported_args, language: 'cpp')

if get_option('detailed_cu_stat')
  add_project_arguments('-DDETAILED_CU_STATS', language: 'cpp')
endif

if get_option('enable_alpha')
  add_project_arguments('-DENABLE_ALPHA', language: 'cpp')
endif

if get_option('enable_mutiview')
  add_project_arguments('-DENABLE_MULTIVIEW=1', language: 'cpp')
endif

if get_option('enable_scc_ext')
  add_project_arguments('-DENABLE_SCC_EXT', language: 'cpp')
endif

cli_sources = files(
  'input/input.cpp',
  'input/timeinput.cpp',
  'input/y4m.cpp',
  'input/yuv.cpp',
  'output/output.cpp',
  'output/raw.cpp',
  # input
  'output/reconplay.cpp',
  'output/y4m.cpp',
  'output/yuv.cpp',
  'abrEncApp.cpp',
  # output
  'abrEncApp.h',
  'x265.cpp',
  'x265.h',
  'x265cli.cpp',
  'x265cli.h',
)

if not cpp.has_header('getopt.h')
  cli_sources += files(
    'compat/getopt/getopt.c',
    'compat/getopt/getopt.h',
  )
  message('Use builtin getopt compat')

  include += include_directories('compat/getopt')

  if msvc_compiler.contains(cpp.get_id())
    add_project_arguments('/wd4100', '/wd4131', language: 'c')
  endif
  if cpp.has_header('string.h')
    add_project_arguments('-DHAVE_STRING_H', language: 'c')
  endif

endif
if get_option('enable_hdr10_plus')
  subdir('dynamicHDR10')
endif

subdir('common')
subdir('encoder')

x265_lib_link = common_lib + encoder_lib

if get_option('enable_hdr10_plus')
  x265_lib_link += hdr10_lib
endif

if target_system == 'windows'
  def_file = configure_file(
    input: 'x265.def-meson.in',
    output: 'x265.def',
    configuration: config,
  )
  x265_lib = library(
    'x265',
    [],
    link_whole: x265_lib_link,
    soversion: x265_build.to_string(),
    vs_module_defs: def_file,
    install: true,
  )
else
  x265_lib = library(
    'x265',
    [],
    link_whole: x265_lib_link,
    soversion: x265_build.to_string(),
    install: true,
  )
endif


if get_option('enable_cli')
  cli_link = {}
  if target_system == 'windows'
    cli_link += {'link_whole': x265_lib_link}    # static link needed on Windows
  else
    cli_link += {'link_with': x265_lib}    # shared works on Unix
  endif
  executable(
    'x265',
    cli_sources,
    include_directories: include,
    cpp_args: _8_bits,
    dependencies: build_dep,
    install: true,
    kwargs: cli_link,
  )
endif

install_headers('x265.h')
pkg = import('pkgconfig')

pkg.generate(
  libraries: x265_lib,
  name: 'x265',
  description: 'H.265/HEVC encoder',
  version: x265_version,
  filebase: 'x265',
  subdirs: '',
)
