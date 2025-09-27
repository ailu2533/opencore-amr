# Test programs build configuration

# Test program sources
amrnb_dec_sources = ['amrnb-dec.c', 'wavwriter.c']
amrnb_enc_sources = ['amrnb-enc.c', 'wavreader.c']
amrnb_enc_sine_sources = ['amrnb-enc-sine.c']
amrwb_dec_sources = ['amrwb-dec.c', 'wavwriter.c']
linkboth_sources = ['linkboth.c']

# Include directories
test_inc = include_directories('.')

# AMR-WB decoder (always built)
amrwb_dec = executable('amrwb-dec',
    amrwb_dec_sources,
    include_directories : test_inc,
    dependencies : opencore_amrwb_dep,
    install : true
)

# AMR-NB programs (conditional)
if amrnb_decoder
    amrnb_dec = executable('amrnb-dec',
        amrnb_dec_sources,
        include_directories : test_inc,
        dependencies : opencore_amrnb_dep,
        install : true
    )
endif

if amrnb_encoder
    amrnb_enc = executable('amrnb-enc',
        amrnb_enc_sources,
        include_directories : test_inc,
        dependencies : opencore_amrnb_dep,
        install : true
    )
    
    amrnb_enc_sine = executable('amrnb-enc-sine',
        amrnb_enc_sine_sources,
        include_directories : test_inc,
        dependencies : [opencore_amrnb_dep, m_dep],
        install : false  # noinst_PROGRAMS
    )
endif

# Link both test program (not installed)
linkboth_deps = [opencore_amrwb_dep]
if amrnb_decoder or amrnb_encoder
    linkboth_deps += opencore_amrnb_dep
endif

linkboth = executable('linkboth',
    linkboth_sources,
    include_directories : test_inc,
    dependencies : linkboth_deps,
    install : false  # noinst_PROGRAMS
)