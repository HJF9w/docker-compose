FROM python:3.15-slim-bookworm@sha256:96599df822d0e1c6bb700014a05c7f3c8cabc6e0f7ff3c4f9f69cee033b4b5d9

# Install system dependencies
RUN apt-get update && apt-get install -y \
    enfuse \
    imagemagick \
    fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*

# Install python dependencies
RUN pip install --no-cache-dir requests influxdb-client Pillow numpy

WORKDIR /app
COPY processor.py .

CMD ["python", "processor.py"]
