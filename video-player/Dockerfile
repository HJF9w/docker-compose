# Use Node LTS
FROM node:26-alpine@sha256:8996bb5821d62a8fd9bb27c1cb07462f3fdce6e47d640c6a881ead0b064ce216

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

