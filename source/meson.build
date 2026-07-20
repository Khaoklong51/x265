project('x265', ['cpp'],
  version: '4.2.0',
  default_options: [
    'cpp_std=gnu++11',
    'b_lto=true',
    'optimization=3',
    'warning_level=2',
  ]
)

cpp = meson.get_compiler('cpp')
host_system = host_machine.system()
host_cpu = host_machine.cpu_family()
target_system = target_machine.system()
target_cpu = target_machine.cpu_family()

git = find_program('git', required: false)
x265_version = meson.project_version()

if git.found()
  tag = run_command(git, 'describe', '--tags', '--abbrev=0', check: false)
  if tag.returncode() == 0
    tag_name = tag.stdout().strip()

    count = run_command(
      git, 'rev-list', tag_name + '..HEAD', '--count',
      check: false
    ).stdout().strip()

    hash = run_command(
      git, 'rev-parse', '--short', 'HEAD',
      check: false
    ).stdout().strip()

    x265_version = tag_name + '+' + count + '-' + hash
  endif
endif

add_project_arguments(
  '-DX265_VERSION=' + x265_version,
  language : 'cpp',
)

# X265_BUILD must be incremented each time the public API is changed
x265_build = 216
add_project_arguments(
  '-Dx265_build=' + x265_build.to_string(),
  language: 'cpp'
)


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
  install_dir : get_option('includedir'),
)

x64_family = ['x86_64', 'aarch64', 'ppc64', 'ppc64le', 'riscv64', 'loongarch64', 's390x']

if ['x86', 'x86_64'].contains(target_cpu)
  message('Detected x86 target processor')
  add_project_arguments(
    '-DX265_ARCH_X86',
    language: 'cpp'
  )
  if target_cpu == 'x86_64'
    message('Detected x86_64 target processor')
    add_project_arguments(
      '-DX86_64',
      language: 'cpp'
    )
  endif
endif

if target_cpu in x64_family and get_option('enable_cet')
    add_project_arguments(
      '-DENABLE_CET',
      language: 'cpp'
    )
endif

build_dep = []

build_dep += dependency('threads')

unix_system = ['cygwin', 'darwin', 'linux']

if unix_system.contains(target_system)
  build_dep += dependency('rt', required: false)
  build_dep += dependency('dl', required: false)
  build_dep += dependency('numa', required: get_option('enable_numa'))
  if get_option('no_atomics')
    add_project_arguments(
      '-DNO_ATOMICS',
      language: 'cpp'
    )
  endif
  if get_option('enable_vmaf')
    build_dep += dependency('vmaf')
    add_project_arguments(
      '-DENABLE_LIBVMAF',
      language: 'cpp'
    )
  endif
endif

if target_system == 'darwin'
  add_project_arguments(
    '-DMACOS',
    language: 'cpp'
  )
endif

include = [include_directories('common', 'encoder')]
msvc_compiler = ['clang-cl', 'intel-cl', 'intel-llvm-cl', 'msvc']


if msvc_compiler.contains(cpp.get_id())
  add_project_arguments(
    '/W4', # Full warnings
    language: 'cpp'
  )
  add_project_arguments(
    '/Ob2', # always inline
    language: 'cpp'
  )
  add_project_arguments(
    '/MP', # multithreaded build
    language: 'cpp'
  )
  # disable Microsofts suggestions for proprietary secure APIs
  add_project_arguments(
    '/D_CRT_SECURE_NO_WARNINGS',
    language: 'cpp'
  )
  if not cpp.has_header('stdint.h')
    include += include_directories('compat/msvc')
  endif
endif

if cpp.has_header('inttypes.h') and not msvc_compiler.contains(cpp.get_id())
  add_project_arguments(
    '-DHAVE_INT_TYPES_H',
    language: 'cpp'
  )
endif

gcc_family = ['intel', 'gcc', 'clang', 'xc32-gcc']

if gcc_family.contains(cpp.get_id())
  add_project_arguments(
    '-Wshadow',
    language: 'cpp'
  )
  add_project_arguments(
    '-D__STDC_LIMIT_MACROS',
    language: 'cpp'
  )
  if cpp.get_id() == 'gcc'
    add_project_arguments(
    '-Wno-class-memaccess',
    language: 'cpp'
    )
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
  add_project_arguments(
    '-DHAVE_GETAUXVAL=1', 
    language: 'cpp'
  )
endif

if cpp.has_header_symbol('sys/auxv.h', 'elf_aux_info')
  add_project_arguments(
    '-DHAVE_ELF_AUX_INFO=1', 
    language: 'cpp'
  )
endif

if get_option('checked_build')
  add_project_arguments(
    '-DCHECKED_BUILD', 
    language: 'cpp'
  )
endif

is_win32 = ['windows', 'cygwin'].contains(target_system)

if is_win32 and get_option('winxp_support')
  # force use of workarounds for CONDITION_VARIABLE and atomic
  # intrinsics introduced after XP
  add_project_arguments(
    '-D_WIN32_WINNT=_WIN32_WINNT_WINXP',
    '-D_WIN32_WINNT_WIN7=0x0601',
    language: 'cpp'
  )
elif is_win32
  # default to targeting Windows 7 for the NUMA APIs
  add_project_arguments(
    '-D_WIN32_WINNT=_WIN32_WINNT_WIN7',
    language: 'cpp'
  )
endif


supported_args = cpp.get_supported_arguments([
  '-Wno-strict-overflow',
  '-Wno-narrowing',
  '-Wno-array-bounds',
  '-ffast-math',
  '-mstackrealign',
  '-fno-exceptions',
])

add_project_arguments(
  supported_args,
  language: 'cpp'
)


if get_option('enable_hdr10_plus')
  subdir('dynamicHDR10')
endif

subdir('common')
subdir('encoder')

if get_option('detailed_cu_stat')
  add_project_arguments(
    '-DDETAILED_CU_STATS',
    language: 'cpp'
  )
endif

if get_option('enable_alpha')
  add_project_arguments(
    '-DENABLE_ALPHA',
    language: 'cpp'
  )
endif

if get_option('enable_mutiview')
  add_project_arguments(
    '-DENABLE_MULTIVIEW=1',
    language: 'cpp'
  )
endif

if get_option('enable_scc_ext')
  add_project_arguments(
    '-DENABLE_SCC_EXT',
    language: 'cpp'
  )
endif

cli_sources = files(
  'x265.cpp',
  'x265.h',
  'x265cli.cpp',
  'x265cli.h',
  'abrEncApp.cpp',
  'abrEncApp.h',

  # input
  'input/input.cpp',
  'input/yuv.cpp',
  'input/y4m.cpp',

  # output
  'output/output.cpp',
  'output/reconplay.cpp',
  'output/yuv.cpp',
  'output/y4m.cpp',
  'output/raw.cpp',
)

if not cpp.has_header('getopt.h')
  cli_sources += files(
    'compat/getopt/getopt.c',
    'compat/getopt/getopt.h',
  )

  include += include_directories('compat/getopt')

  if msvc_compiler.contains(cpp.get_id())
    add_project_arguments(
      '/wd4100',
      '/wd4131',
      '-DHAVE_STRING_H=1',
      language: 'cpp',
    )
  endif
endif

def_file = disabler()

if target_system == 'windows'
  def_file = configure_file(
    input: 'x265.def.in',
    output: 'x265.def',
    copy: true
  )
endif

x265_lib_link = common_lib + encoder_lib

if get_option('enable_hdr10_plus')
  x265_lib_link += hdr10_lib
endif

if target_system == 'windows'
  def_file = configure_file(
    input: 'x265.def.in',
    output: 'x265.def',
    copy: true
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
  executable(
    'x265',
    cli_sources,
    include_directories: include,
    cpp_args: _8_bits,
    link_with: x265_lib,
    dependencies: build_dep,
    install: true,
  )
endif

install_headers('x265.h')
pkg = import('pkgconfig')

pkg.generate(
    libraries : x265_lib,
    name : 'x265',
    description : 'H.265/HEVC encoder',
    version : x265_version,
    filebase : 'x265',
    subdirs : '',
)