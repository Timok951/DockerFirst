FROM dart:stable AS build

WORKDIR /app

COPY calc.dart .

RUN dart compile exe calc.dart -o calc

FROM debian:bookworm-slim

WORKDIR /app

COPY --from=build /app/calc /app/calc

CMD ["/app/calc"]
