FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
    xterm \
    x11-apps \
    xauth \
    openjdk-17-jre \ 
    && rm -rf /var/lib/apt/lists/*

ENV DISPLAY=host.docker.internal:0

CMD ["xeyes"]

