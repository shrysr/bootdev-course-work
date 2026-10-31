FROM debian:stable-slim

# Copy source destination
COPY learn-docker-go-server-with-env /bin/goserver

# Add env variable
ENV PORT=8991

# Start the server
CMD ["/bin/goserver"]
