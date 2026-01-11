FROM ubuntu:24.04

# docker build --platform=linux/amd64 -t rm_processor .

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update -y

# https://stackoverflow.com/questions/58997430/how-to-install-chromium-in-docker-based-on-ubuntu-19-10-and-20-04
# If this stops working, maybe use: https://github.com/scheib/chromium-latest-linux
RUN apt install -y curl
RUN curl -LO https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb \
    && apt install -y ./google-chrome-stable_current_amd64.deb \
    && rm google-chrome-stable_current_amd64.deb 

RUN apt install -y git \
    python3 python3-pip python3-venv \
    libcairo2 libcairo2-dev

RUN python3 -m venv remarks_venv \
    && . /remarks_venv/bin/activate \
    # first install remarks
    && pip install git+https://github.com/avncharlie/remarks \
    # then install rmc WITH custom fonts (overwriting remarks rmc)
    && git clone https://github.com/avncharlie/rmc-scrybbling \
    && cd /rmc-scrybbling/src/rmc/assets/fonts \
    && ./download_remarkable_fonts.sh \
    && pip install -e /rmc-scrybbling
