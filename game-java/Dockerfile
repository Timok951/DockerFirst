FROM openjdk:17-jdk-slim

LABEL version = "1.0"

WORKDIR /workdir/java

COPY . /workdir/java/

RUN javac game.java

CMD ["java", "game"]
