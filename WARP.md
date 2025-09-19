# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

The Kura MCP Server is a TypeScript-based Model Context Protocol (MCP) server that provides seamless integration with Eclipse Kura IoT gateways through their REST APIs. It enables AI assistants and MCP clients to interact with Kura instances for device management, configuration, and monitoring tasks.

## Development Commands

### Essential Development Tasks
```bash
# Install dependencies
npm install

# Build the project (TypeScript compilation)
npm run build

# Start production server
npm start

# Start development server with auto-reload
npm run dev

# Run linting
npm run lint

# Run tests
npm test

# Prepare for distribution (builds the project)
npm prepare
```

### Docker Development
```bash
# Build and run with Docker Compose
docker-compose up -d

# Build and run with development profile (includes Kura simulator)
docker-compose --profile simulator up -d

# Build Docker image directly
docker build -t kura-mcp-server .
```

## Architecture Overview

### Core Components

**McpServer** (`src/services/McpServer.ts`)
- Main MCP server implementation using the MCP SDK
- Defines and handles all available MCP tools for Kura integration
- Manages multiple Kura client instances
- Provides tools for system properties, configuration management, snapshots, cloud connections, package management, services, and security

**KuraClient** (`src/services/KuraClient.ts`)
- REST API client for Eclipse Kura instances
- Handles authentication via session cookies with automatic re-authentication
- Implements retry logic with exponential backoff
- Supports both HTTP and HTTPS with configurable SSL validation
- Maps to Kura's REST API endpoints for all supported operations

**ConfigService** (`src/services/ConfigService.ts`)
- Singleton service for configuration management
- Supports multiple configuration sources with precedence order:
  1. Environment variable `KURA_MCP_CONFIG` pointing to config file
  2. `./kura-mcp-config.json` in current directory
  3. `~/.kura-mcp-config.json` in home directory
  4. `/etc/kura-mcp/config.json` system-wide configuration
  5. Environment variables for individual settings
- Validates configuration using Zod schemas

### Type System

**Configuration Types** (`src/types/config.ts`)
- `KuraInstanceConfig`: Configuration for individual Kura instances
- `McpServerConfig`: Main server configuration
- Full Zod validation schemas with defaults

**Kura API Types** (`src/types/kura.ts`)
- Complete TypeScript type definitions for all Kura REST API responses
- Includes system properties, configurations, cloud connections, snapshots, services, security objects
- All types have corresponding Zod schemas for runtime validation

### Multi-Instance Architecture

The server supports connecting to multiple Kura instances simultaneously. Each instance is configured with:
- Connection details (host, port, protocol)
- Authentication credentials
- Timeout and retry settings
- SSL validation preferences

Instances are referenced by name in MCP tool calls, allowing AI assistants to work with multiple gateways in a single session.

## Configuration Patterns

### File-based Configuration
```json
{
  "port": 3000,
  "logLevel": "info", 
  "kuraInstances": {
    "local-dev": {
      "name": "Development Gateway",
      "host": "localhost",
      "port": 8080,
      "protocol": "http",
      "username": "admin",
      "password": "admin",
      "validateSSL": false
    },
    "production": {
      "name": "Production Gateway", 
      "host": "192.168.1.100",
      "port": 443,
      "protocol": "https",
      "username": "admin",
      "password": "secure-password",
      "validateSSL": true
    }
  }
}
```

### Environment Variable Configuration
Use the pattern `KURA_INSTANCE_{NAME}_{PROPERTY}` for instance-specific settings:
```bash
export KURA_INSTANCE_LOCAL_HOST=localhost
export KURA_INSTANCE_LOCAL_USERNAME=admin
export KURA_INSTANCE_LOCAL_PASSWORD=admin
```

## MCP Integration

### Available Tools

The server exposes these MCP tools:

**System Information**
- `kura_get_system_properties` - System properties with optional filtering
- `kura_get_framework_properties` - OSGi framework properties  
- `kura_test_connection` - Connection validation

**Configuration Management** 
- `kura_get_configurations` - All component configurations
- `kura_get_configuration` - Specific component by PID
- `kura_update_configuration` - Update component properties

**Snapshot Management**
- `kura_get_snapshots` - List configuration snapshots
- `kura_create_snapshot` - Create new snapshot
- `kura_rollback_snapshot` - Rollback to snapshot

**Cloud Connectivity**
- `kura_get_cloud_connections` - Cloud connection status
- `kura_connect_cloud` / `kura_disconnect_cloud` - Control connections

**Package & Service Management**
- `kura_get_packages` - Deployment packages
- `kura_install_package` - Install packages
- `kura_get_services` - OSGi services

**Security Management**  
- `kura_get_users` - User accounts
- `kura_get_certificates` - Certificate store

### Adding New Tools

1. Add tool definition in `McpServer.ts` `setupHandlers()` method with proper JSON schema
2. Implement handler logic in the `handleToolCall()` method  
3. Add corresponding API method to `KuraClient.ts` if needed
4. Update type definitions in `types/kura.ts` for new data structures
5. Test with various Kura instances to ensure compatibility

## Development Guidelines

### Error Handling
- All API calls use axios retry with configurable attempts and delays
- Authentication failures trigger automatic re-authentication  
- Network errors are logged with appropriate context
- Configuration validation provides detailed error messages

### Session Management
- Kura sessions use JSESSIONID cookies
- Automatic session establishment and renewal
- Session cookies are preserved across requests

### Logging
- Configurable log levels: debug, info, warn, error
- Structured logging for troubleshooting
- Configuration summary printed on startup

### Type Safety
- Full TypeScript implementation with strict mode
- Runtime validation using Zod schemas
- Type definitions match Kura REST API specifications

## Testing and Validation

### Local Testing with Kura
The project includes Docker Compose configuration with Eclipse Kura simulator for testing:
```bash
docker-compose --profile simulator up -d
```

### Configuration Validation
The server validates all configuration on startup and provides detailed error messages for misconfigurations.

### Health Checks
Docker health checks are configured to monitor server status.