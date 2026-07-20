bit_depth = get_option('bit_depth')

nasm = find_program('nasm', required: false)
have_nasm = nasm.found() and get_option('enable_assembly')

compile_args = []


if have_nasm
  add_languages('nasm', native: false)
endif

if have_nasm
  compile_args += ['-DENABLE_ASSEMBLY']
endif

_12_bits = ['-DHIGH_BIT_DEPTH', '-DX265_DEPTH=12', '-DX265_NS=x265_12bit']
_10_bits = ['-DHIGH_BIT_DEPTH', '-DX265_DEPTH=10', '-DX265_NS=x265_10bit']
_8_bits  = ['-DX265_DEPTH=8', '-DEXPORT_C_API', '-DX265_NS=x265']
if bit_depth.contains('12')
    _8_bits += ['-DLINKED_12BIT']
endif
if bit_depth.contains('10')
    _8_bits += ['-DLINKED_10BIT']
endif

# Matching nasm-side defines (asm.NS macros / BIT_DEPTH switches inside
# x86inc.asm live entirely on HIGH_BIT_DEPTH / BIT_DEPTH / X265_NS — the
# other C++-only macros above, e.g. -DEXPORT_C_API, are irrelevant to nasm
# and are intentionally left out here).
_12_bits_nasm = ['-DHIGH_BIT_DEPTH=1', '-DBIT_DEPTH=12', '-DX265_NS=x265_12bit']
_10_bits_nasm = ['-DHIGH_BIT_DEPTH=1', '-DBIT_DEPTH=10', '-DX265_NS=x265_10bit']
_8_bits_nasm  = ['-DHIGH_BIT_DEPTH=0', '-DBIT_DEPTH=8',  '-DX265_NS=x265']

have_strtok_r = cpp.has_function(
    'strtok_r',
    prefix: '#include <string.h>'
)

if have_strtok_r
    compile_args += ['-DHAVE_STRTOK_R=1']
endif



_8bit_source = [files()]
_10bit_source = [files()]
_12bit_source = [files()]

# Shared nasm flags: architecture width, PIC, stack alignment, and the -I
# path so x86inc.asm/x86util.asm resolve. These apply to every bit depth,
# so they go on the nasm language globally rather than being repeated per
# target.
if have_nasm
    nasm_common_args = ['-DARCH_X86_64=@0@'.format(target_cpu == 'x86_64' ? 1 : 0)]
    if get_option('b_staticpic') or get_option('default_library') != 'static'
        nasm_common_args += '-DPIC'
    endif
    if cpp.get_id() in gcc_family
        nasm_common_args += '-DHAVE_ALIGNED_STACK=1'
    else
        nasm_common_args += '-DHAVE_ALIGNED_STACK=0'
    endif
    nasm_common_args += ['-I', meson.current_source_dir() / 'x86' / '']
endif

if get_option('enable_assembly') and  ['x86', 'x86_64'].contains(target_cpu)
    if gcc_family.contains(cpp.get_id())
        compile_args += ['-Wno-unused-parameter']
        compile_args += ['-msse3', '-mssse3', '-msse4.1']
        if cpp.get_id() == 'clang'
            compile_args += ['-Wno-shadow']
        endif
    endif
    c_srcs = files(
        'x86/asm-primitives.cpp',
        'vec/vec-primitives.cpp',
        'vec/dct-sse3.cpp',
        'vec/dct-ssse3.cpp',
        'vec/dct-sse41.cpp',
    )

    # Bit-depth-agnostic asm (shared by every bit depth)
    a_srcs = files(
        'x86/pixel-a.asm',
        'x86/const-a.asm',
        'x86/cpu-a.asm',
        'x86/ssd-a.asm',
        'x86/mc-a.asm',
        'x86/mc-a2.asm',
        'x86/pixel-util8.asm',
        'x86/blockcopy8.asm',
        'x86/pixeladd8.asm',
        'x86/dct8.asm',
        'x86/seaintegral.asm',
    )

    # 8-bit-only asm — this was missing entirely before; without it
    # common_8bit fails to link (undefined sad/intrapred/ipfilter/loopfilter
    # symbols referenced from asm-primitives.cpp's dispatch tables).
    a_srcs_8bit = files(
        'x86/sad-a.asm',
        'x86/intrapred8.asm',
        'x86/intrapred8_allangs.asm',
        'x86/v4-ipfilter8.asm',
        'x86/h-ipfilter8.asm',
        'x86/ipfilter8.asm',
        'x86/loopfilter.asm',
    )

    # High-bit-depth (10/12-bit) asm — shared between the two since the
    # actual bit width is selected at compile time via BIT_DEPTH.
    a_srcs_hbd = files(
        'x86/sad16-a.asm',
        'x86/intrapred16.asm',
        'x86/v4-ipfilter16.asm',
        'x86/h4-ipfilter16.asm',
        'x86/h-ipfilter16.asm',
        'x86/ipfilter16.asm',
        'x86/loopfilter.asm',
    )

    _8bit_source  += c_srcs + a_srcs + a_srcs_8bit
    _10bit_source += c_srcs + a_srcs + a_srcs_hbd
    _12bit_source += c_srcs + a_srcs + a_srcs_hbd
endif

compile_args += ['-Wno-narrowing']
if have_nasm
    if target_cpu == 'x86_64'
        compile_args += ['-DX265_ARCH_X86=1', '-DX86_64=1']
    else
        compile_args += ['-DX265_ARCH_X86=1']
    endif
endif
winxp_source = files()
if is_win32
    winxp_source += files('winxp.h', 'winxp.cpp')
endif

common_sources = files(
    'primitives.cpp',
    'pixel.cpp',
    'dct.cpp',
    'lowpassdct.cpp',
    'ipfilter.cpp',
    'intrapred.cpp',
    'loopfilter.cpp',
    'constants.cpp',
    'cpu.cpp',
    'version.cpp',
    'threading.cpp',
    'threadpool.cpp',
    'wavefront.cpp',
    'md5.cpp',
    'bitstream.cpp',
    'yuv.cpp',
    'shortyuv.cpp',
    'picyuv.cpp',
    'common.cpp',
    'param.cpp',
    'frame.cpp',
    'framedata.cpp',
    'cudata.cpp',
    'slice.cpp',
    'lowres.cpp',
    'piclist.cpp',
    'predict.cpp',
    'scalinglist.cpp',
    'quant.cpp',
    'deblock.cpp',
    'scaler.cpp',
    'ringmem.cpp',
    'temporalfilter.cpp',
)

common_sources += winxp_source

conmon_inc = include_directories('.', '../encoder', '..')

common_lib = [static_library(
    'common_8bit',
    common_sources + _8bit_source,
    include_directories: conmon_inc,
    cpp_args: compile_args + _8_bits,
    nasm_args: _8_bits_nasm + nasm_common_args,
    dependencies: build_dep,
)]

if bit_depth.contains('12')
    common_lib += [static_library(
        'common_12bit',
        common_sources + _12bit_source,
        include_directories: conmon_inc,
        cpp_args: compile_args + _12_bits,
        nasm_args: _12_bits_nasm + nasm_common_args,
        dependencies: build_dep,
    )]
endif

if bit_depth.contains('10')
    common_lib += [static_library(
        'common_10bit',
        common_sources + _10bit_source,
        include_directories: conmon_inc,
        cpp_args: compile_args + _10_bits,
        nasm_args: _10_bits_nasm + nasm_common_args,
        dependencies: build_dep,
    )]
endif
