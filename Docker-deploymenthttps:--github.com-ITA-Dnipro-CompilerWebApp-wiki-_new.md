# Dockerfile

Actual Dockerfile look like as follows:

```
FROM rust:1.40 as builder

ENV RUST_BACKTRACE=1

ENV ROCKET_ADDRESS=0.0.0.0
ENV ROCKET_PORT=8000

EXPOSE 8000

RUN rustup toolchain install nightly
RUN rustup default nightly

#WORKDIR /usr/src/compiler-web-app
#COPY CompilerWebApp-develop .

#RUN cargo install --path ./webapp
#CMD ["webapp"]

#RUN mkdir ./webapp/certificates
#COPY ../CompilerWebApp-develop/webapp/certificates ./webapp/certificates

#WORKDIR /usr/src/CompilerWebApp/webapp
#RUN cargo build

#CMD ["cargo", "run"]
```

# Build Docker container

```
docker build -t compiler-web-app-docker .
```


# Run Docker-container

```
docker run -ti -p 8000:8000 \
    -v /mnt/d/rust/compiler-web-app-docker/CompilerWebApp:/usr/src/CompilerWebApp \
    -w /usr/src/CompilerWebApp/webapp \
    compiler-web-app-docker \
    /bin/bash -c "cargo build && cargo run"
```