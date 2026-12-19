# Стадия сборки
FROM rust:latest AS builder

WORKDIR /app

# Копируем манифесты и исходники
COPY Cargo.toml ./
COPY src ./src

# Собираем release-бинарник
RUN cargo build --release

# Финальный минимальный образ
FROM debian:bookworm-slim

WORKDIR /app

# Копируем скомпилированный бинарник (имя = name из Cargo.toml)
COPY --from=builder /app/target/release/rust-app .

CMD ["./rust-app"]