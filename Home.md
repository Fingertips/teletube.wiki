# Getting started

Teletube and the SWITCHtube API are under **active development** and things **will break**!

## Install

    curl -L -o ~/Downloads/Teletube.zip https://github.com/Fingertips/teletube/releases/download/v0.0.3/Teletube.zip
    cd ~/Downloads
    unzip Teletube.zip
    mv Teletube.app /Applications
    /Applications/Teletube.app/Contents/MacOS/teletube --help

## Troubleshooting

If you get a message about a binary not allowed to run because it was downloaded from the internet, this may help:

    xattr -d com.apple.quarantine /Applications/Teletube.app/Contents/MacOS/teletube
