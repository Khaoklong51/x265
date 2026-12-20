  aarch64_neon_flag = ['-march=armv8-a']
  aarch64_neon_dotprog_flag = ['-march=armv8.2-a+dotprod']
  aarch64_neon_i8mm_flag = ['-march=armv8.2-a+dotprod+i8mm']
  aarch64_sve_flag = ['-march=armv8.2-a+dotprod+i8mm+sve']
  aarch64_sve2_flag = ['-march=armv9-a+i8mm+sve2']
  aarch64_sve2_bitperm_flag = ['-march=armv9-a+i8mm+sve2-bitperm']
  if get_option('enable_neon')
    compile_args += ['-DHAVE_NEON']
  endif
  if get_option('enable_neon_dotprod')
    compile_args += ['-DHAVE_NEON_DOTPROD']
  endif
  if get_option('enable_neon_i8mm')
    compile_args += ['-DHAVE_NEON_I8MM']
  endif
  if get_option('enable_sve')
    compile_args += ['-DHAVE_SVE']
  endif
  if get_option('enable_sve2')
    compile_args += ['-DHAVE_SVE2']
  endif
  if get_option('enable_sve2_bitperm')
    compile_args += ['-DHAVE_SVE2_BITPERM']
  endif

  conmon_inc += include_directories('aarch64/')

  c_srcs_neon = files(
    'aarch64/arm64-utils.cpp',
    'aarch64/asm-primitives.cpp',
    'aarch64/dct-prim.cpp',
    'aarch64/filter-prim.cpp',
    'aarch64/intrapred-prim.cpp',
    'aarch64/loopfilter-prim.cpp',
    'aarch64/mem-neon.h',
    'aarch64/pixel-prim.cpp',
    'aarch64/sao-prim.cpp',
  )
  c_srcs_neon_dotprod = files(
    'aarch64/filter-neon-dotprod.cpp',
    'aarch64/pixel-prim-neon-dotprod.cpp',
  )
  c_srcs_neon_i8mm = files(
    'aarch64/filter-neon-i8mm.cpp',
  )
  c_srcs_sve = files(
    'aarch64/dct-prim-sve.cpp',
    'aarch64/filter-prim-sve.cpp',
    'aarch64/pixel-prim-sve.cpp',
    'aarch64/sao-prim-sve.cpp',
  )
  c_srcs_sve2 = files(
    'aarch64/pixel-prim-sve2.cpp',
    'aarch64/sao-prim-sve2.cpp',
  )

  a_srcs = files(
    'aarch64/asm.S',
    'aarch64/blockcopy8.S',
    'aarch64/intrapred.S',
    'aarch64/mc-a.S',
    'aarch64/p2s.S',
    'aarch64/pixel-util.S',
    'aarch64/sad-a.S',
    'aarch64/ssd-a.S',
  )
  a_srcs_neon_dotprod = files(
    'aarch64/sad-neon-dotprod.S',
    'aarch64/ssd-neon-dotprod.S',
  )
  a_srcs_sve = files(
    'aarch64/asm-sve.S',
    'aarch64/p2s-sve.S',
    'aarch64/pixel-util-sve.S',
    'aarch64/ssd-a-sve.S',
  )
  a_srcs_sve2 = files(
    'aarch64/mc-a-sve2.S',
    'aarch64/pixel-util-sve2.S',
  )
  a_srcs_sve2_bitperm = files(
    'aarch64/pixel-util-sve2-bitperm.S',
  )

  if gcc_family.contains(cpp.get_id())
    compile_args += ['--param=inline-unit-growth=100']
  endif

  aarch64_features = [
    ['neon', c_srcs_neon, a_srcs, aarch64_neon_flag],
    ['neon_dotprod', c_srcs_neon_dotprod, a_srcs_neon_dotprod, aarch64_neon_dotprog_flag],
    ['neon_i8mm', c_srcs_neon_i8mm, [], aarch64_neon_i8mm_flag],
    ['sve', c_srcs_sve, a_srcs_sve, aarch64_sve_flag],
    ['sve2', c_srcs_sve2, a_srcs_sve2, aarch64_sve2_flag],
    ['sve2_bitperm', [], a_srcs_sve2_bitperm, aarch64_sve2_bitperm_flag],
  ]

  aarch64_bit_depths = [['8bit', _8_bits]]
  if bit_depth.contains('10')
    aarch64_bit_depths += [['10bit', _10_bits]]
  endif
  if bit_depth.contains('12')
    aarch64_bit_depths += [['12bit', _12_bits]]
  endif

  aarch64_lib = []

  foreach bd : aarch64_bit_depths
    bd_name = bd[0]
    bd_defs = bd[1]

    foreach feat : aarch64_features
      feat_name = feat[0]
      feat_cpp = feat[1]
      feat_asm = feat[2]
      feat_flags = feat[3]

      all_srcs = feat_cpp + feat_asm
      if all_srcs.length() == 0
        continue
      endif

      lib_kwargs = {
        'include_directories': conmon_inc,
        'dependencies': build_dep,
      }
      if feat_cpp.length() > 0
        lib_kwargs += {'cpp_args': compile_args + feat_flags + bd_defs, 'c_args': compile_args + ['-DENABLE_ASSEMBLY'],}
      endif
      if feat_asm.length() > 0
        lib_kwargs += {'asm_args': feat_flags + bd_defs + ['-DENABLE_ASSEMBLY'],}
      endif

      aarch64_lib += [
        static_library(
          'aarch64_' + feat_name + '_' + bd_name,
          all_srcs,
          kwargs: lib_kwargs,
        ),
      ]
    endforeach
  endforeach