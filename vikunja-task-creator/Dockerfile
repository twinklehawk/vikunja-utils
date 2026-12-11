FROM gcr.io/distroless/java21-debian13:nonroot@sha256:249e69f52732caa6fe4d316fbad209a624ca9652f9c3f61a0dfc91105bdee0e3

LABEL org.opencontainers.image.title=vikunja-task-creator
LABEL org.opencontainers.image.url=https://github.com/twinklehawk/vikunja-task-creator
LABEL org.opencontainers.image.source=https://github.com/twinklehawk/vikunja-task-creator
LABEL org.opencontainers.image.description="Vikunja Task Creator"
LABEL org.opencontainers.image.licenses=MIT

COPY build/libs /app
WORKDIR /app

CMD ["vikunja-task-creator.jar"]
