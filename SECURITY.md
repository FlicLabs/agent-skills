# Security Policy

## Reporting a Vulnerability

Please report security issues for GeminiLaunch MCP or these agent skills directly to **support@geminilaunch.com** (or via https://www.geminilaunch.com/contact).

- Do not open public GitHub issues for suspected security vulnerabilities.
- Include reproduction steps and affected URLs/tools; we acknowledge reports within 48 hours.
- All MCP tool calls authenticate over OAuth 2.1 PKCE or scoped user API keys against `https://www.geminilaunch.com/api/mcp` with strict per-user ownership isolation.
