# Getting started

Teletube and the SWITCHtube API are under **active development** and things **will break**!

## Install

    curl -L -o ~/Downloads/Teletube.zip https://github.com/Fingertips/teletube/releases/download/v0.0.3/Teletube.zip
    cd ~/Downloads
    unzip Teletube.zip
    rm -Rf __MACOSX 
    mv Teletube.app /Applications
    xattr -d com.apple.quarantine /Applications/Teletube.app/Contents/MacOS/teletube
