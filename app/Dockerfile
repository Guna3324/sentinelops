FROM python:3.12-slim

WORKDIR /app
RUN useradd -r -u 10001 appuser
COPY app.py .
USER 10001

ARG APP_VERSION=v1.0.0
ENV PORT=8080
ENV APP_VERSION=${APP_VERSION}
EXPOSE 8080

CMD ["python", "app.py"]
