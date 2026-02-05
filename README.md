# Caddy Revamped

A custom Caddy web server build with Cloudflare DNS support and security plugins, optimized for reverse proxy deployments with automatic HTTPS.

## Features

- 🔐 **Automatic HTTPS** with Let's Encrypt
- ☁️ **Cloudflare DNS** integration for DNS-01 challenge
- 🛡️ **Caddy Security** plugin for authentication and authorization
- 🐳 **Docker-ready** with Docker Compose support
- 🔄 **Reverse proxy** configuration examples
- 📝 **Structured logging** in JSON format

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Cloudflare API token (for DNS challenges)
- Domain name(s) pointed to your server

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/dghassan98/caddy-revamped.git
   cd caddy-revamped
   ```

2. Create a `.env` file with your environment variables:
   ```bash
   CLOUDFLARE_API_TOKEN=your_cloudflare_api_token_here
   ```

3. Update the `Caddyfile` with your domain configurations

4. Build and start the container:
   ```bash
   docker-compose up -d --build
   ```

## Configuration

### Caddyfile

Edit the `Caddyfile` to configure your domains and reverse proxy targets. The included example demonstrates:

- Multiple domain routing
- Cloudflare DNS-01 challenge
- Real IP forwarding through Cloudflare
- Security headers
- JSON logging
- OAuth2/Keycloak integration (commented out)

### Docker Compose

The `docker-compose.yml` file includes:
- Automatic container restart
- Port mappings for HTTP/HTTPS
- Volume mounts for persistence
- Environment variable support
- Network configuration

### Environment Variables

Required environment variables:

| Variable | Description |
|----------|-------------|
| `CLOUDFLARE_API_TOKEN` | Your Cloudflare API token with DNS edit permissions |

## Deployment

### Using Docker Compose

```bash
docker-compose up -d --build
```

### Manual Build

```bash
docker build -t caddy-revamped .
docker run -d \
  -p 80:80 \
  -p 443:443 \
  -v ./Caddyfile:/etc/caddy/Caddyfile \
  -v caddy_data:/data \
  -v caddy_config:/config \
  -e CLOUDFLARE_API_TOKEN=your_token \
  caddy-revamped
```

## Included Plugins

- **[caddy-dns/cloudflare](https://github.com/caddy-dns/cloudflare)** - Cloudflare DNS provider for ACME DNS challenges
- **[caddy-security](https://github.com/greenpau/caddy-security)** - Authentication, authorization, and user identity management

## Directory Structure

```
caddy-revamped/
├── Caddyfile           # Main Caddy configuration
├── Dockerfile          # Custom Caddy build with plugins
├── docker-compose.yml  # Docker Compose orchestration
├── .env.example        # Example environment variables
├── .gitignore          # Git ignore patterns
└── README.md           # This file
```

## Security Notes

- Never commit your `.env` file or certificates to version control
- The `caddy_data` and `caddy_config` directories are excluded from git
- Ensure your Cloudflare API token has minimal required permissions
- Review and customize security headers in the Caddyfile

## Logs

Caddy logs are written to `/var/log/caddy/access.log` inside the container in JSON format. Mount this directory to persist logs:

```yaml
volumes:
  - ./logs:/var/log/caddy
```

## Updating

To update Caddy or plugins:

1. Rebuild the container:
   ```bash
   docker-compose up -d --build
   ```

2. Check the Caddy version:
   ```bash
   docker exec caddy_revamped caddy version
   ```

## License

This project uses Caddy web server which is licensed under the Apache License 2.0.

## Acknowledgments

- [Caddy](https://caddyserver.com/) - The web server
- [xcaddy](https://github.com/caddyserver/xcaddy) - Custom Caddy builder
- [caddy-dns/cloudflare](https://github.com/caddy-dns/cloudflare) - Cloudflare DNS plugin
- [caddy-security](https://github.com/greenpau/caddy-security) - Security plugin

## Support

For Caddy-specific issues, please refer to the [official Caddy documentation](https://caddyserver.com/docs/).

For issues with this setup, please open an issue in this repository.
