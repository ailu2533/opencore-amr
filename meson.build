project('opencore-amr', ['c', 'cpp'],
    version : '0.1.6',
    license : 'Apache-2.0',
    meson_version : '>=0.49.0',
    default_options : [
        'warning_level=1',
        'cpp_std=c++11',
        'c_std=c99'
    ]
)

pkg = import('pkgconfig')

# Configuration options
compile_as_c = get_option('compile-as-c')
gcc_armv5 = get_option('gcc-armv5')
amrnb_encoder = get_option('amrnb-encoder')
amrnb_decoder = get_option('amrnb-decoder')
examples = get_option('examples')

# Global definitions
global_c_args = []
global_cpp_args = []

if gcc_armv5
    global_c_args += ['-DPV_CPU_ARCH_VERSION=5', '-DPV_COMPILER=1']
    global_cpp_args += ['-DPV_CPU_ARCH_VERSION=5', '-DPV_COMPILER=1']
endif

if compile_as_c
    global_c_args += ['-std=c99']
endif

if not amrnb_decoder
    global_c_args += ['-DDISABLE_AMRNB_DECODER']
    global_cpp_args += ['-DDISABLE_AMRNB_DECODER']
endif

if not amrnb_encoder
    global_c_args += ['-DDISABLE_AMRNB_ENCODER']
    global_cpp_args += ['-DDISABLE_AMRNB_ENCODER']
endif

add_project_arguments(global_c_args, language : 'c')
add_project_arguments(global_cpp_args, language : 'cpp')

# Include directories
oscl_inc = include_directories('oscl')

# Check for dependencies
m_dep = declare_dependency()
cc = meson.get_compiler('c')
if cc.has_function('sin', prefix : '#include <math.h>')
    # Math functions are available
elif cc.find_library('m', required : false).found()
    m_dep = cc.find_library('m')
endif

# Check for headers
has_stdint_h = cc.has_header('stdint.h')
has_stdlib_h = cc.has_header('stdlib.h')
has_string_h = cc.has_header('string.h')

# Check for functions
has_memset = cc.has_function('memset', prefix : '#include <string.h>')

# Version information for shared libraries
# Following the pattern from configure.ac: current[:revision[:age]]
amrnb_version = '0.5.0'  # corresponds to 0:5:0
amrwb_version = '0.5.0'  # corresponds to 0:5:0

# Build subdirectories
subdir('amrnb')
subdir('amrwb')

if examples
    subdir('test')
endif

# Summary
summary({
    'Compile as C' : compile_as_c,
    'GCC ARMv5 optimizations' : gcc_armv5,
    'AMR-NB encoder' : amrnb_encoder,
    'AMR-NB decoder' : amrnb_decoder,
    'Examples' : examples,
}, section : 'Configuration', bool_yn : true)