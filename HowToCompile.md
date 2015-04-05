Here's how to compile klystrack. You need both the klystrack project and the klystron project (which provides the synth and graphical routines):

    mkdir klystrack-repos
    cd klystrack-repos
    git clone https://github.com/kometbomb/klystrack.git
    git clone https://github.com/kometbomb/klystron.git
    cd klystrack
    make 

You now have the main executable in klystrack-repos/klystrack/bin.debug

The theme files you also need are in klystrack-repos/klystrack/res after the make. Depending on the build settings, the res directory has to be copied where the executable is or in /usr/lib/klystrack. On Windows, the first is the default. On Linux, the latter. The keymap directory goes next to the res directory.

You of course also need the suitable SDL2 and SDL2_image development libraries.