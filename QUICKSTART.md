# Kura MCP Server - Quick Start Guide

This guide will get you up and running with the Kura MCP Server in minutes.

## Prerequisites

- Node.js 18 or higher
- Access to a running Eclipse Kura instance
- Basic knowledge of Kura's REST API endpoints

## 1. Installation

```bash
# Clone or create the project directory
cd kura-mcp-server

# Install dependencies
npm install

# Build the project
npm run build
```

## 2. Configuration

### Option A: Configuration File

Create a `kura-mcp-config.json` file:

```json
{
  "kuraInstances": {
    "local": {
      "name": "Local Kura Development",
      "host": "localhost",
      "port": 8080,
      "protocol": "http",
      "username": "admin",
      "password": "admin",
      "validateSSL": false
    }
  }
}
```

### Option B: Environment Variables

```bash
export KURA_INSTANCE_LOCAL_HOST=localhost
export KURA_INSTANCE_LOCAL_PORT=8080
export KURA_INSTANCE_LOCAL_USERNAME=admin
export KURA_INSTANCE_LOCAL_PASSWORD=admin
export KURA_INSTANCE_LOCAL_PROTOCOL=http
export KURA_INSTANCE_LOCAL_VALIDATE_SSL=false
```

## 3. Start the Server

```bash
# Production mode
npm start

# Development mode (with auto-reload)
npm run dev
```

## 4. Test the Connection

The server will start and automatically validate the configuration. You should see output like:

```
=== Kura MCP Server Configuration ===
Port: 3000
Log Level: info
Request Timeout: 30000ms
Max Request Size: 1048576 bytes

Configured Kura Instances:
  local:
    Host: localhost:8080
    Protocol: http
    Username: admin
    Validate SSL: false
    Timeout: 30000ms
    Retry Attempts: 3
=====================================
Kura MCP Server started
Configured instances: local
```

## 5. Use with Claude Desktop

Add to your Claude Desktop MCP configuration:

```json
{
  "mcpServers": {
    "kura": {
      "command": "node",
      "args": ["/path/to/kura-mcp-server/dist/index.js"],
      "env": {
        "KURA_INSTANCE_LOCAL_HOST": "localhost",
        "KURA_INSTANCE_LOCAL_USERNAME": "admin",
        "KURA_INSTANCE_LOCAL_PASSWORD": "admin"
      }
    }
  }
}
```

If you are running the MCP server with NPM and using the configuration file, set the `KURA_MCP_CONFIG` environment variable:

```json
{
  "mcpServers": {
    "kura": {
      "command": "node",
      "args": ["/path/to/kura-mcp-server/dist/index.js"],
      "env": {
        "KURA_MCP_CONFIG": "/path/to/kura-mcp-config.json"
      }
    }
  }
}
```

## 6. Available Commands

Once connected, you can use these tools:

- `kura_test_connection` - Test connection to Kura
- `kura_get_system_properties` - Get system properties
- `kura_get_configurations` - List all component configurations
- `kura_get_snapshots` - List configuration snapshots
- `kura_create_snapshot` - Create a new snapshot
- `kura_get_cloud_connections` - List cloud connections
- And many more!

## Example Usage

Ask Claude to:

> "Use kura_test_connection with instance 'local' to verify the connection to my Kura gateway"

> "Get all system properties from the local Kura instance using kura_get_kura_properties"

> "Create a configuration snapshot on the local instance using kura_create_snapshot"

## Troubleshooting

### Common Issues

1. **Connection refused**: Check if Kura is running and accessible
2. **Authentication failed**: Verify username/password in configuration
3. **SSL errors**: Set `validateSSL: false` for development setups
4. **Port conflicts**: Change the MCP server port in configuration

### Debug Mode

Enable verbose logging:

```bash
export KURA_MCP_LOG_LEVEL=debug
npm start
```

## Docker Deployment

For containerized deployment:

```bash
# Using Docker Compose
docker-compose up -d

# Using Docker directly
docker build -t kura-mcp-server .
docker run -p 3000:3000 \
  -e KURA_INSTANCE_LOCAL_HOST=host.docker.internal \
  -e KURA_INSTANCE_LOCAL_USERNAME=admin \
  -e KURA_INSTANCE_LOCAL_PASSWORD=admin \
  kura-mcp-server
```

## Next Steps

- Explore all available MCP tools in the [README](README.md)
- Configure multiple Kura instances
- Set up production authentication and SSL
- Create custom tools for specific use cases

For detailed documentation, see [README.md](README.md).