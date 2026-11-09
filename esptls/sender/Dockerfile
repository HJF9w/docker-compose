FROM python:3.15.2-alpine@sha256:a0f2e268f2ce8f3709611a90054ec6a8ae31f6251f5896b8648b9bb99835e30a
RUN pip install --no-cache-dir requests
WORKDIR /app
COPY telegram_sender.py .
CMD ["python", "telegram_sender.py"]
