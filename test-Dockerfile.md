`# Use the official image as a parent image`
`FROM ubuntu:18.04`
`# Run the commands`
`RUN apt-get update`
`RUN apt-get install sudo`
`RUN adduser --disabled-password --gecos '' docker`
`RUN adduser docker sudo`
`RUN echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers`
`USER docker`
`RUN sudo apt-get update`
`RUN sudo apt-get install wamerican`
`RUN sudo apt-get install make`
`RUN sudo apt install build-essential xz-utils curl -y`
`RUN sudo curl -SL http://releases.llvm.org/9.0.0/clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz | sudo tar -xJC .`
`RUN sudo mv clang+llvm-9.0.0-x86_64-linux-gnu-ubuntu-18.04 clang_9.0.0`
`RUN sudo mv clang_9.0.0 /usr/local`
`RUN export PATH=/usr/local/clang_9.0.0/bin:$PATH`
`RUN export LD_LIBRARY_PATH=/usr/local/clang_9.0.0/lib:$LD_LIBRARY_PATH`
`RUN sudo ldconfig`
`RUN sudo add-apt-repository ppa:mhier/libboost-latest -y`
`RUN sudo apt update`
`RUN sudo apt-get --purge remove libboost-all-dev libboost-dev libboost-doc`
`RUN sudo apt-get install -f`
`RUN sudo apt autoremove`
`RUN sudo dpkg --configure -a`
`RUN sudo apt-get clean`
`RUN sudo apt-get update`
`RUN sudo apt-get install libboost1.70-dev -y`
`RUN sudo add-apt-repository ppa:ubuntu-toolchain-r/test`
`RUN sudo apt-get update`
`RUN sudo apt-get install g++-9 -y`
`#you should have git clone https://github.com/questrel/dtree.git in your local dtree folder`
`COPY ./dtree /dtree`
`CMD sudo ls `
`CMD sudo ls dtree/*`
