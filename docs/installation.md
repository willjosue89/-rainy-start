# Installation Guide

## Overview

This guide explains how to deploy Rainy Start as a locally hosted Firefox dashboard on Linux using Python and systemd.

## Prerequisites

- Linux distribution with systemd
- Python 3
- Mozilla Firefox
- New Tab Override extension
- Git

## 1. Clone the Repository

```bash
git clone https://github.com/willjosue89/-rainy-start.git
cd ./-rainy-start
```

## 2. Prepare the Application Directory

```bash
mkdir -p ~/Firefox-Custom
cp -r src/. ~/Firefox-Custom/
```

## 3. Install the systemd User Service

```bash
mkdir -p ~/.config/systemd/user
cp config/firefox-startpage.service ~/.config/systemd/user/
```

## 4. Enable and Start the Service

```bash
systemctl --user daemon-reload
systemctl --user enable --now firefox-startpage.service
```

## 5. Verify Service Status

```bash
systemctl --user status firefox-startpage.service
```

The service should report an active (running) status.

## 6. Access the Dashboard

Open Firefox and navigate to:

http://127.0.0.1:8080/rainy-start.html

## 7. Configure Firefox

Install the New Tab Override extension.

Select the custom URL option and enter:

http://127.0.0.1:8080/rainy-start.html

The dashboard should now appear whenever a new tab is opened.

## Security Considerations

- The HTTP server binds exclusively to the IPv4 loopback interface.
- The service runs without root privileges.
- No external web hosting is required.
- No inbound firewall rules or port forwarding are required.
- The Python HTTP server is intended for local use, not production hosting.

## Troubleshooting

Check the service logs:

```bash
journalctl --user -u firefox-startpage.service -n 50
```

Restart the service:

```bash
systemctl --user restart firefox-startpage.service
```

If the wallpaper does not load, verify that the assets directory
and wallpaper.png exist inside ~/Firefox-Custom.

## Uninstallation

```bash
systemctl --user disable --now firefox-startpage.service
rm ~/.config/systemd/user/firefox-startpage.service
systemctl --user daemon-reload
```

Remove the New Tab Override configuration to restore the default
Firefox new tab behavior.
