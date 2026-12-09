FROM python:3.15.3-alpine@sha256:48c53a5a356e3f955049f568808a1497e3d2fed2db1f792b6525218e3bf7d8c7
RUN pip install --no-cache-dir requests
WORKDIR /app
COPY telegram_sender.py .
CMD ["python", "telegram_sender.py"]
