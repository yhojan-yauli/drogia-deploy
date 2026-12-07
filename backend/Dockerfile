FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace
ENV GRADLE_OPTS="-Dorg.gradle.jvmargs=-Xmx1g -Dfile.encoding=UTF-8"
COPY gradlew gradlew
COPY gradle gradle
COPY build.gradle.kts settings.gradle.kts ./
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew --no-daemon --console=plain dependencies
COPY src src
RUN ./gradlew --no-daemon --console=plain clean bootJar -x test \
    && cp "$(find build/libs -maxdepth 1 -name '*.jar' ! -name '*-plain.jar' | head -n 1)" /workspace/app.jar

FROM eclipse-temurin:21-jre
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/* \
    && groupadd --system app && useradd --system --gid app --home-dir /app --no-create-home app \
    && mkdir -p /app/storage /app/logs && chown -R app:app /app 
COPY --from=build --chown=app:app /workspace/app.jar /app/app.jar
USER app
EXPOSE 8080
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -Duser.timezone=America/Lima"
HEALTHCHECK --interval=15s --timeout=5s --start-period=90s --retries=10 CMD curl -sS -o /dev/null http://127.0.0.1:8080/ || exit 1
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]