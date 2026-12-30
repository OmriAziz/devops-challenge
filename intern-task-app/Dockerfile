# Build stage:
FROM python:3.11-slim-bookworm AS build
WORKDIR /src
COPY app/app.py .
RUN python -m py_compile app.py

# Runtime stage: 
FROM gcr.io/distroless/python3-debian12:nonroot
WORKDIR /app
COPY --from=build /src/app.py .
ENV PORT=8080
EXPOSE 8080
USER 65532:65532
STOPSIGNAL SIGINT
CMD ["app.py"]