hdr10_args = ['-DENABLE_HDR10_PLUS']

if gcc_family.contains(cpp.get_id())
    hdr10_args += ['-D__STDC_LIMIT_MACROS']
    if target_system == 'windows'
        hdr10_args += ['-mpreferred-stack-boundary=2']
    endif
endif


lib_sources = files(
    'json11/json11.cpp',
    'JsonHelper.cpp', 
    'metadataFromJson.cpp', 
    'SeiMetadataDictionary.cpp',
    'api.cpp'
)

hdr10_lib = static_library(
    'hdr10',
    lib_sources,
    include_directories: include_directories('.'),
    cpp_args: hdr10_args
)