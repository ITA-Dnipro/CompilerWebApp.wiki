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

```

# Build Docker container

To build Docker container such command must be used:

```
docker build -t compiler-web-app-docker .
```


# Run Docker-container

To run Docker container such command must be used:

```
docker run -ti -p 8000:8000 \
    -v /mnt/d/rust/compiler-web-app-docker/CompilerWebApp:/usr/src/CompilerWebApp \
    -w /usr/src/CompilerWebApp/webapp \
    compiler-web-app-docker \
    /bin/bash -c "cargo build && cargo run"
```

Here we mount a "volume" (`-v` option) with CompilerWebApp source code from local directory:

`/mnt/d/rust/compiler-web-app-docker/CompilerWebApp`

to directory in Docker-image:

`/usr/src/CompilerWebApp`


Then we choose working directory in Docker-image (`-w` option) with executive binary:

`/usr/src/CompilerWebApp/webapp`

And after setting Docker-image name - `compiler-web-app-docker` build and run **CompilerWebApp**:

`/bin/bash -c "cargo build && cargo run"`











#WORKDIR /usr/src/compiler-web-app
#COPY CompilerWebApp-develop .

#RUN cargo install --path ./webapp
#CMD ["webapp"]

#RUN mkdir ./webapp/certificates
#COPY ../CompilerWebApp-develop/webapp/certificates ./webapp/certificates

#WORKDIR /usr/src/CompilerWebApp/webapp
#RUN cargo build

#CMD ["cargo", "run"]

