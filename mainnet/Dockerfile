FROM golang:1.23

WORKDIR /work

RUN \
    apt-get update && apt-get install -y git build-essential && \
    git clone https://github.com/XinFinOrg/XDPoSChain.git xdcchain && \
    (cd xdcchain && git checkout --detach 68b00c7e5c9ac1c3226f101c495f65a8f6d4e0ee && make)

RUN cp /work/xdcchain/build/bin/XDC /usr/bin && chmod +x /usr/bin/XDC && \
    rm -rf xdcchain

COPY genesis.json /work/genesis.json
COPY bootnodes.list /work/bootnodes.list
COPY start-node.sh /work/start-node.sh

EXPOSE 8545
EXPOSE 8555
EXPOSE 30303

ENTRYPOINT ["bash","/work/start-node.sh"]
