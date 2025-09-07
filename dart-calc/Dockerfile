FROM dart:stable AS build

LABEL version = "1.0"

WORKDIR /app

COPY pubsec.* ./
COPY . .

RUN dart pub get --offline
RUN dart compile exe bin/server.dart -o bin/server

FROM scratch
COPY --from=build /runtime/ /
COPY --from=build /app/bin/server /app/bin/


EXPOSE 8080

CMD [ "/app/bin/server"]