encoder_cpp_args = []

if gcc_family.contains(cpp.get_id())
  encoder_cpp_args += ['-Wno-uninitialized']

  if cpp.has_argument('-Wno-strict-overflow')
    # Ideally compile slicetype.cpp separately if only it needs this flag.
  endif
elif msvc_compiler.contains(cpp.get_id())
  encoder_cpp_args += ['/wd4701']
endif

if bit_depth.contains('10')
  encoder_cpp_args += ['-DLINKED_10BIT=1']
endif

if bit_depth.contains('12')
  encoder_cpp_args += ['-DLINKED_12BIT=1']
endif

# The ONNX include dir and the ONNXRuntime library are provided
# project-wide via add_project_arguments / add_project_link_arguments
# (same net effect as CMake's add_definitions + include_directories(SYSTEM)).
#
# You only need to add the OpenMP flag if it applies to a single source:
mlctu_sources = files('mlctu.cpp')

encoder_sources = files(
  'analysis.cpp',
  'api.cpp',
  'bitcost.cpp',
  'dpb.cpp',
  'encoder.cpp',
  'entropy.cpp',
  'frameencoder.cpp',
  'framefilter.cpp',
  'level.cpp',
  'motion.cpp',
  'nal.cpp',
  'ratecontrol.cpp',
  'reference.cpp',
  'sao.cpp',
  'search.cpp',
  'sei.cpp',
  'slicetype.cpp',
  'threadedme.cpp',
  'weightPrediction.cpp',
)
mlctu_args = []
if get_option('enable_mlctupred')
  if openmp_dep.found()
    mlctu_args += openmp_dep    # -fopenmp or /openmp
  endif
  # Add mlctu_sources to the encoder library with mlctu_args
  encoder_sources += mlctu_sources
  # ...or build a dedicated static lib and `link_whole` it into encoder_lib.
endif

encoder_inc = include_directories('.', '../common', '..')

encoder_lib = [
  static_library(
    'encoder_8bit',
    encoder_sources,
    include_directories: encoder_inc,
    cpp_args: encoder_cpp_args + _8_bits + mlctu_args,
    dependencies: build_dep,
  ),
]

if bit_depth.contains('12')
  encoder_lib += [
    static_library(
      'encoder_12bit',
      encoder_sources,
      include_directories: encoder_inc,
      cpp_args: compile_args + _12_bits + mlctu_args,
      dependencies: build_dep,
    ),
  ]
endif

if bit_depth.contains('10')
  encoder_lib += [
    static_library(
      'encoder_10bit',
      encoder_sources,
      include_directories: encoder_inc,
      cpp_args: compile_args + _10_bits + mlctu_args,
      dependencies: build_dep,
    ),
  ]
endif
