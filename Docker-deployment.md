TBD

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