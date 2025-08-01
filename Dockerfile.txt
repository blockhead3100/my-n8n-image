# Start with the official n8n image as the base
FROM n8nio/n8n:latest

# Set your custom environment variables
# These will be baked into the image, so they will be present every time you run it.
# IMPORTANT: DO NOT put sensitive information like passwords directly in the Dockerfile if you plan to share the image publicly.
# For public images, it's better to set these variables at runtime or use a .env file with Docker Compose.
# However, for a private custom image, this is a valid approach.
ENV N8N_BASIC_AUTH_ACTIVE=true
ENV N8N_BASIC_AUTH_USER=admin
ENV N8N_BASIC_AUTH_PASSWORD=admin
# Add any other environment variables you need
# For example, N8N_HOST, N8N_PORT, etc.

# Expose the default n8n port
EXPOSE 5678

# The volume mapping is not part of the image itself, but is a runtime configuration.
# We'll handle this when we run the container, but you can add a VOLUME instruction
# to hint that this directory should be a persistent volume.
# This helps ensure data is saved outside the container's lifecycle.
VOLUME ["/home/node/.n8n"]

# Set the default command to run n8n
CMD ["n8n"]