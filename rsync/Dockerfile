FROM ubuntu:24.04

# this all must be run in an aarch64 docker container
# build: docker build -t static_rsync .
# run: docker run --rm -it -v "$(pwd)":/out static_rsync

RUN apt update -y
RUN apt install -y git
RUN apt install -y gcc g++ gawk autoconf automake python3-cmarkgfm
RUN apt install -y acl libacl1-dev
RUN apt install -y attr libattr1-dev
RUN apt install -y libxxhash-dev
RUN apt install -y libzstd-dev
RUN apt install -y liblz4-dev
RUN apt install -y libssl-dev
RUN apt install -y make

RUN git clone https://github.com/RsyncProject/rsync
RUN cd rsync && git fetch --tags 
# go to latest release
RUN cd rsync && git checkout $(git describe --tags "$(git rev-list --tags --max-count=1)")

# go to latest release
RUN cd rsync && ./configure CFLAGS="-static" 
RUN cd rsync && make

# copy to bind mounted /out folder
VOLUME /out
CMD cp /rsync/rsync /out/
