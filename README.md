# Home Server Setup

This repository documents my personal home server setup running **Ubuntu Server**. It includes Docker, Portainer, File Browser, Tailscale, and other services to create a fully functional and accessible environment.

## System Information
- **OS:** Ubuntu Server
- **Access:** SSH (`ssh mechanic@<server-ip>`)
- **Docker:** Installed and running

## Docker Management

### Portainer
Web GUI to manage Docker containers.

### File Browser
Web-based file manager for organizing and accessing files.

## Remote Access

### Tailscale
Securely access your server from anywhere:
- Already installed and running
- Invite other devices via email to join your network

## Server Management
- **Shutdown:** The server can be safely shut down remotely via SSH or console.

## Future Steps
Planned tools and expansions for the server:
- **DuckDNS/Cloudflare**: Free remote access and domain management
- **Media Server**: Plex, Jellyfin, or similar for personal media streaming
- **Home Automation**: Home Assistant or Node-RED for IoT integration
- **Game Servers**: Hosting console or PC games for personal or shared play
- **Backup Solutions**: Automated backups for important data
- **Monitoring & Alerts**: Tools like Netdata or Grafana for system monitoring
- **Additional Dockerized Services**: Expand containerized services for productivity, collaboration, or utilities

## Notes
- Ensure container ports do not conflict with each other
- Manage passwords securely
- Docker volumes persist data independently of containers
