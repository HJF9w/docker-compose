# Use Node LTS
FROM node:26-alpine@sha256:c6ad9e9c1d80f6eb607c26b4b0a132ff7a2344fad1c78ea3baa2a7d4c8de6d94

# Install ffmpeg for thumbnail generation (optional)
RUN apk add --no-cache ffmpeg

WORKDIR /app

# copy package files first for caching
COPY package.json package-lock.json* ./
RUN npm install --production

# copy app
COPY . .

# create data and thumbs dirs with permissive perms
RUN mkdir -p /app/data /app/thumbs && chmod -R 755 /app/data /app/thumbs

EXPOSE 3000

ENTRYPOINT ["./entrypoint.sh"]
CMD ["npm", "start"]

