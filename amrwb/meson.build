# AMR-WB library build configuration

# Include directories
amrwb_inc = include_directories(
    '.',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/include',
    '../opencore/codecs_v2/audio/gsm_amr/common/dec/include'
)

# AMR-WB library sources
amrwb_sources = [
    'wrapper.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/agc2_amr_wb.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/band_pass_6k_7k.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/dec_acelp_2p_in_64.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/dec_acelp_4p_in_64.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/dec_alg_codebook.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/dec_gain2_amr_wb.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/deemphasis_32.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/dtx_decoder_amr_wb.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/get_amr_wb_bits.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/highpass_400hz_at_12k8.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/highpass_50hz_at_12k8.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/homing_amr_wb_dec.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/interpolate_isp.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/isf_extrapolation.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/isp_az.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/isp_isf.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/lagconceal.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/low_pass_filt_7k.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/median5.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/mime_io.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/noise_gen_amrwb.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/normalize_amr_wb.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/oversamp_12k8_to_16k.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/phase_dispersion.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/pit_shrp.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/pred_lt4.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/preemph_amrwb_dec.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/pvamrwbdecoder.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/pvamrwb_math_op.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/q_gain2_tab.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/qisf_ns.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/qisf_ns_tab.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/qpisf_2s.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/qpisf_2s_tab.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/scale_signal.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/synthesis_amr_wb.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/voice_factor.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/wb_syn_filt.cpp',
    '../opencore/codecs_v2/audio/gsm_amr/amr_wb/dec/src/weight_amrwb_lpc.cpp'
]

# Build library
libopencore_amrwb = shared_library('opencore-amrwb',
    amrwb_sources,
    include_directories : [oscl_inc, amrwb_inc],
    dependencies : m_dep,
    version : amrwb_version,
    soversion : '0',
    install : true
)

# Install headers
install_headers(['dec_if.h', 'if_rom.h'],
    subdir : 'opencore-amrwb'
)

# Generate pkg-config file
pkg.generate(libopencore_amrwb,
    name : 'opencore-amrwb',
    description : 'Adaptive Multi-Rate Wideband speech codec library',
    version : meson.project_version(),
    subdirs : ['opencore-amrwb']
)

# Export dependency for other parts of the project
opencore_amrwb_dep = declare_dependency(
    link_with : libopencore_amrwb,
    include_directories : [oscl_inc, amrwb_inc],
    dependencies : m_dep
)