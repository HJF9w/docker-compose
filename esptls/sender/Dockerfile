FROM python:3.15.2-alpine@sha256:1656b7eaf309cadf99069ea9de335c7f67a8355789cfc6f1835a05818996f081
RUN pip install --no-cache-dir requests
WORKDIR /app
COPY telegram_sender.py .
CMD ["python", "telegram_sender.py"]
