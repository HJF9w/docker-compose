# Use Node LTS
FROM node:26-alpine@sha256:40cd011b55415bc894e45b02fdd5a5dfde056921b7d23a64c74f80497af48797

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

