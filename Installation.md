# Installation

Go to the [DEPhT homepage](https://github.com/chg60/DEPhT.git) to see how to install using Anaconda. This is by far the easiest approach on MacOS and Linux. Depending on the Anaconda version, it may or may not work on Windows. Aside from its simplicity, the Anaconda approach will compile dependencies better able to use your computer's resources, which means DEPhT will run faster.

# MacOS

You will need to have some components of the Xcode developer toolkit installed in order to manually compile the dependencies. If these Xcode components are not already installed, attempting to compile any of these dependencies should trigger an Xcode pop-up window that helps you install the requisite tools. We will assume you already have some recent flavor of Python3 installed (3.6 or higher). All tools will be installed in the system-wide location _/usr/local/_ by default.

Download, compile, and install Aragorn:

    curl http://www.ansikte.se/ARAGORN/Downloads/aragorn1.2.41.c > aragorn1.2.41.c
    gcc -O3 -ffast-math -finline-functions -o aragorn aragorn1.2.40.c
    sudo cp aragorn /usr/local/bin/aragorn

Download, compile, and install Prodigal:

    git clone https://github.com/hyattpd/Prodigal.git && cd Prodigal
    sudo make install

Download pre-compiled MacOS binary for MMseqs2, and move to system-wide location:

    curl https://mmseqs.com/latest/mmseqs-osx-universal.tar.gz > mmseqs-osx-universal.tar.gz
    tar -xvzf mmseqs-osx-universal.tar.gz && sudo mv mmseqs /usr/local/

Download pre-compiled MacOS binaries for HHsuite3, and move to system-wide location:

    curl https://mmseqs.com/hhsuite/hhsuite-osx-universal.tar.gz > hhsuite-osx-universal.tar.gz
    tar -xvzf hhsuite-osx-universal.tar.gz && sudo mv hhsuite /usr/local/

Download pre-compiled MacOS binaries for BLAST, and move to system-wide location:

    curl https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.12.0+-x64-macosx.tar.gz > ncbi-blast-2.12.0+-x64-macosx.tar.gz
    tar -xvzf ncbi-blast-2.12.0+-x64-macosx.tar.gz && sudo mv ncbi-blast-2.12.0+ /usr/local/

Make MMseqs2, HHsuite3, and NCBI-BLAST+ programs globally executable:

    echo "# Make DEPhT dependencies globally executable" >> ~/.zshrc
    echo "export PATH=$PATH:/usr/local/mmseqs/bin:/usr/local/hhsuite/bin:/usr/local/ncbi-blast-2.12.0+/bin" >> ~/.zshrc

Download DEPhT and install its Python dependencies:

    git clone https://github.com/chg60/DEPhT.git && cd DEPhT
    pip3 install -U -r requirements.txt

You should now be able to invoke DEPhT's help menu (as seen on the [DEPhT homepage](https://github.com/chg60/DEPhT.git)):

    cd src
    python3 -m depht

# Linux

Instructions not available yet.

# Windows

Instructions not available yet.