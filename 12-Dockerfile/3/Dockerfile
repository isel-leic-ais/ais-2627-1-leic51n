FROM ubuntu
LABEL org.opencontainers.image.authors="joao.trindade@isel.pt"

USER root

RUN apt-get -qq -y update && \
    apt-get -qq -y upgrade && \
    apt-get -y autoclean && \
    apt-get -y autoremove && \
    rm -rf /var/lib/apt/lists/*

ENV HOME=/home/ais

# Create user "ais"
RUN useradd -m ais && \
    cp /root/.bashrc ${HOME} && \
    mkdir ${HOME}/work && \
    chown -R --from=root ais ${HOME}

WORKDIR ${HOME}/work
USER ais

CMD ["/bin/sh"]
