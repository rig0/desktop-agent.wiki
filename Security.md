# Security

Desktop Agent is designed with security as a core principle. This page outlines the security features, best practices, and recommendations for secure deployment.

## Security Philosophy

Desktop Agent implements a defense-in-depth approach with multiple layers of protection:

1. **Deny by Default**: Only explicitly allowed operations are permitted
2. **Least Privilege**: Minimal permissions required for operation
3. **Input Validation**: All inputs are validated before processing
4. **Audit Logging**: Security-relevant events are logged
5. **Secure Defaults**: Security features enabled by default where possible

## Security Features

### Command Execution Security

The Commands module provides multiple security layers:

**Layer 1: Command Whitelisting**
- Only commands defined in `commands.ini` can execute
- Module must be explicitly enabled
- No dynamic command execution

**Layer 2: Input Validation**
- Command keys validated with regex patterns
- Length limits enforced
- Special character restrictions

**Layer 3: Shell Control**
- Shell interpretation disabled by default
- Explicit `shell_features = true` required for shell metacharacters
- Safe argument parsing with `shlex.split()`

**Layer 4: Platform Targeting**
- Commands can be restricted to specific platforms
- Prevents cross-platform execution errors
- Platform validation before execution

**Layer 5: Audit Logging**
- All command executions logged
- Full context captured (command, user, result)
- Failed attempts logged

See [Commands Module](Modules-Commands) for implementation details.

### API Authentication

The REST API module supports Bearer token authentication:

**Authentication Methods**:
- Header: `Authorization: Bearer <token>`
- Query parameter: `?auth_token=<token>`

**Security Features**:
- Constant-time token comparison (prevents timing attacks)
- Failed attempt logging with IP addresses
- Security headers (X-Content-Type-Options, X-Frame-Options, X-XSS-Protection)

**Token Generation**:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

> [!IMPORTANT]
> API authentication is MANDATORY. The API module will not start without a configured auth_token. All API requests require a valid Bearer token.

See [API Module](Modules-API) for implementation details.

### MQTT Security

**Connection Security**:
- Username/password authentication required
- Configurable connection retry with exponential backoff
- Connection state tracking

**Last Will and Testament (LWT)**:
- Automatic offline status on unexpected disconnect
- Retained availability messages
- Helps detect connectivity issues

**Topic Structure**:
- Namespaced under `desktop/{device_id}/`
- Prevents topic collisions
- Clear ownership and organization

See [MQTT Module](Modules-MQTT) and [Architecture](Architecture) for details.

### Configuration Security

**File Protection**:
- Store configuration files with appropriate permissions
- Protect `config.ini` and `commands.ini` from unauthorized access
- Use environment-specific settings (dev/prod)

**Sensitive Data**:
- MQTT passwords in config files
- API tokens in config files
- IGDB credentials in config files

> [!IMPORTANT]
> On multi-user systems, restrict config file access to the Desktop Agent user only. Use file permissions (chmod 600 on Linux) to prevent unauthorized access.

### Update Security

The Updates module includes security features:

**Version Tracking**:
- Signature validation prevents replay attacks
- Version verification before download
- Atomic updates preserve existing installation on failure

**Channel Separation**:
- Stable, beta, and nightly channels
- Controlled rollout of updates
- Version tracking per channel

See [Updates Module](Modules-Updates) for details.

## Security Best Practices

### 1. Authentication

- **Always** configure API authentication if API module is enabled
- Use strong, randomly generated tokens
- Rotate tokens periodically
- Never commit tokens to version control

### 2. Command Configuration

- Only add commands you understand and trust
- Avoid `shell_features = true` unless absolutely necessary
- Test commands manually before adding to `commands.ini`
- Use platform targeting to prevent errors
- Review and audit command list regularly

### 3. Network Security

- Use firewall rules to restrict API access to trusted IPs
- Consider using a reverse proxy with HTTPS for internet-facing APIs
- Keep MQTT broker on internal network when possible
- Use VPN for remote access instead of exposing services publicly

### 4. File Permissions

**Linux**:
```bash
# Restrict config file access
chmod 600 ~/DesktopAgent/data/config.ini
chmod 600 ~/DesktopAgent/data/commands.ini

# Ensure Desktop Agent user owns files
chown $USER:$USER ~/DesktopAgent/data/*.ini
```

**Windows**:
- Use NTFS permissions to restrict config file access
- Grant access only to your user account
- Remove inherited permissions if on shared system

### 5. Monitoring and Logging

- Regularly review logs in `data/` directory
- Monitor for failed authentication attempts
- Watch for unexpected command executions
- Set up alerts for suspicious activity

### 6. Updates

- Keep Desktop Agent updated to receive security fixes
- Use stable or beta channels for production
- Review changelog before major updates
- Test updates in non-production environment first

### 7. Least Privilege

- Don't run Desktop Agent as root/administrator unless necessary
- Grant only required permissions for commands
- Use sudo with specific commands rather than full root access
- Consider containerization for additional isolation

## Security Checklist

Use this checklist when deploying Desktop Agent:

### Initial Setup
- [ ] Configure strong MQTT broker password
- [ ] Set API authentication token (if API enabled)
- [ ] Review and understand all enabled modules
- [ ] Set appropriate file permissions on config files
- [ ] Test all configured commands in safe environment

### Network Security
- [ ] Configure firewall rules
- [ ] Restrict API access to trusted networks
- [ ] Use internal network for MQTT broker
- [ ] Consider reverse proxy for internet access

### Ongoing Maintenance
- [ ] Review logs weekly for suspicious activity
- [ ] Audit command list monthly
- [ ] Rotate API tokens quarterly
- [ ] Keep Desktop Agent updated
- [ ] Review enabled modules and disable unused features

## Security Considerations by Module

### Commands Module
- Highest security risk due to command execution
- Requires careful configuration
- Regular auditing recommended
- See [Commands Module](Modules-Commands)

### API Module
- Network exposure requires authentication
- Implement IP restrictions
- Use HTTPS in production
- See [API Module](Modules-API)

### Game Monitor
- Requires IGDB API credentials
- No significant security risk
- Credentials stored in config file
- See [Game Monitor](Modules-Game-Monitor)

### Media Monitor
- Monitors local media playback only
- No network exposure
- No significant security risk
- See [Media Monitor](Modules-Media-Monitor)

### Updates Module
- Downloads code from GitHub
- Version verification recommended
- Use stable channel for production
- See [Updates Module](Modules-Updates)

## Reporting Security Issues

If you discover a security vulnerability in Desktop Agent:

1. **Do not** open a public GitHub issue
2. Contact the project maintainer directly
3. Provide detailed information about the vulnerability
4. Allow time for fix development before public disclosure

## Additional Resources

- [Architecture - Security Architecture](Architecture#security-architecture)
- [Commands - Security Design](Modules-Commands#security-design)
- [API - Security Features](Modules-API#security)
- [Configuration Guide](Configuration)
