# Getting started

Teletube and the SWITCHtube API are under **active development** and things **will break**!

## Install

    curl -L -o ~/Downloads/teletube.tar.bz2 https://github.com/Fingertips/teletube/releases/download/v0.0.3/teletube-macos.tar.bz2
    cd ~/Downloads
    tar -xvjf teletube.tar.bz2
    sudo mkdir -p /usr/local/bin
    mv teletube /usr/local/bin
    xattr -d com.apple.quarantine /usr/local/bin/teletube
