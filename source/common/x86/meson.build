  avx2_compile_args = []
  sse3_compile_args = []
  ssee3_compile_args = []
  sse41_compile_args = []
  if gcc_family.contains(cpp.get_id())
    avx2_compile_args += ['-mavx2']
    sse3_compile_args += ['-msse3']
    ssee3_compile_args += ['-mssse3']
    sse41_compile_args += ['-msse4.1']
  elif msvc_compiler.contains(cpp.get_id())
    avx2_compile_args += ['/arch:AVX2']
    sse3_compile_args += ['/arch:SSE2']
    ssee3_compile_args += ['/arch:SSE2']
    sse41_compile_args += ['/arch:SSE2']
  endif
  x86_features = [
    ['avx2', avx2_srcs, avx2_compile_args],
    ['sse3', sse3_srcs, sse3_compile_args],
    ['ssee3', ssee3_srcs, ssee3_compile_args],
    ['sse41', sse41_srcs, sse41_compile_args],
  ]

  # Bit-depth table: [name, defines]
  x86_bit_depths = [['8bit', _8_bits]]
  if bit_depth.contains('10')
    x86_bit_depths += [['10bit', _10_bits]]
  endif
  if bit_depth.contains('12')
    x86_bit_depths += [['12bit', _12_bits]]
  endif

  x86_lib = []

  foreach bd : x86_bit_depths
    bd_name = bd[0]
    bd_defs = bd[1]
    foreach feat : x86_features
      x86_lib += [
        static_library(
          'common_' + feat[0] + '_' + bd_name,
          feat[1],
          include_directories: conmon_inc,
          cpp_args: compile_args + feat[2] + bd_defs,
          dependencies: build_dep,
        ),
      ]
    endforeach
  endforeach