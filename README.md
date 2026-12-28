# Rainy Start — Self-Hosted Browser Dashboard

![Dashboard Overview](evidence/01-dashboard-overview.png)

## Project Overview

Rainy Start is a self-hosted, customizable Firefox dashboard featuring animated weather effects, interactive environmental controls, ambient audio, a real-time clock, web search and quick-access shortcuts.

The application was deployed on Ubuntu using a Python HTTP server managed through a systemd user service.

This project combines frontend development, Linux system administration, network security, troubleshooting and technical documentation.

## Project Objectives

- Deploy a customized browser dashboard.
- Implement interactive weather and animation controls.
- Configure automated local web hosting.
- Manage application availability through systemd.
- Restrict network exposure to the loopback interface.
- Improve source code maintainability.
- Document deployment and troubleshooting procedures.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling and atmospheric effects |
| JavaScript | Interactive controls and dynamic functionality |
| Canvas API | Rain animation rendering |
| Web Audio API | Ambient rain audio |
| Python 3 | Local HTTP server |
| systemd | Service management and startup automation |
| Ubuntu Linux | Deployment environment |
| Mozilla Firefox | Application interface |
| Git and GitHub | Version control and documentation |

## Application Features

- Real-time clock and date.
- Integrated web search.
- Quick-access website shortcuts.
- Animated rainfall.
- Adjustable rain intensity.
- Atmospheric cloud and mist effects.
- Optional distant lightning.
- Simulated coffee steam and lantern flickering.
- Optional ambient rain sounds.
- Persistent user preferences.
- Collapsible settings menu.

## Interactive Weather Controls

The dashboard provides configurable environmental effects, allowing users to customize the visual and audio experience.

![Interactive Weather Settings](evidence/02-interactive-weather-settings.png)

## System Architecture

```text
Firefox Browser
       |
       | HTTP
       v
127.0.0.1:8080
       |
       v
Python HTTP Server
       |
       v
Local Application Directory
       |
       +-- HTML / CSS / JavaScript
       +-- Wallpaper Asset

systemd User Service
       |
       +-- Startup Automation
       +-- Process Management
       +-- Failure Recovery
```

## Linux Service Deployment

The Python HTTP server is managed through a dedicated systemd user service.

The service is configured to start automatically upon user login and restart in the event of a process failure.

### Deployment Verification

| Verification | Result |
|---|---|
| Service installation | Successful |
| Service enabled | Verified |
| Service running | Verified |
| HTTP requests | Successful |
| Wallpaper asset loading | Successful |

![Systemd Service Status](evidence/03-systemd-service-status.png)

## Network Security

The HTTP server is configured to bind exclusively to the IPv4 loopback interface.

This configuration prevents direct access to the server through external network interfaces.

Security considerations include:

- Loopback-only network binding.
- Non-root service execution.
- No required inbound firewall exceptions.
- No required router port forwarding.
- Local hosting of application assets.
- Minimal external dependencies.

### Network Verification

The listening socket was inspected using the Linux ss utility to confirm that the application was listening on 127.0.0.1:8080.

![Loopback Network Verification](evidence/04-loopback-network-verification.png)

## Source Code Refactoring

The initial application contained a Base64-encoded wallpaper embedded directly within the HTML source.

Although functional, this approach resulted in an unnecessarily large HTML file that GitHub could not display normally.

The wallpaper was extracted into a dedicated assets directory, improving source code readability and maintainability.

| Metric | Original | Refactored |
|---|---|---|
| HTML file size | Approximately 2.78 MB | Approximately 9.36 KB |
| Wallpaper storage | Embedded Base64 | External PNG asset |
| GitHub source visibility | Limited | Readable |
| Maintainability | Limited | Improved |

The refactored application was tested locally to confirm that the dashboard continued to display correctly.

## Performance Considerations

The application incorporates techniques intended to reduce unnecessary resource consumption:

- Rain rendering limited to approximately 30 FPS.
- Animation suspension when the browser tab is hidden.
- Adjustable animation intensity.
- Optional animation and audio controls.
- Lightweight local HTTP hosting.

### Observed Server Resource Usage

| Resource | Observed Value |
|---|---|
| Memory usage | 20.1 MB |
| Peak memory usage | 21.3 MB |
| Cumulative CPU time | 296 ms |

These values represent a single observation of the Python server process and do not include Firefox rendering or GPU consumption.

## Troubleshooting and Problem Resolution

| Issue | Resolution |
|---|---|
| JavaScript clock unavailable through extension local-file mode | Switched to local HTTP hosting |
| Manual server startup required | Configured a systemd user service |
| Large HTML source file | Extracted embedded wallpaper |
| GitHub unable to display source | Reduced HTML file size |
| Potential network exposure | Restricted server to loopback interface |
| Missing favicon HTTP 404 | Identified as non-critical |

## Repository Structure

```text
-rainy-start/
├── config/
│   └── firefox-startpage.service
├── docs/
│   └── installation.md
├── evidence/
│   ├── 01-dashboard-overview.png
│   ├── 02-interactive-weather-settings.png
│   ├── 03-systemd-service-status.png
│   └── 04-loopback-network-verification.png
├── src/
│   ├── assets/
│   │   └── wallpaper.png
│   └── rainy-start.html
└── README.md
```

## Installation

See the [Installation Guide](docs/installation.md) for deployment instructions, service configuration, Firefox integration and troubleshooting.

## Skills Demonstrated

- Linux system administration
- Service configuration and automation
- Network socket verification
- HTTP server deployment
- Frontend development
- Application troubleshooting
- Source code refactoring
- Version control
- Technical documentation
- Security-conscious deployment

## Lessons Learned

This project provided practical experience with deploying and maintaining a locally hosted web application.

It reinforced the importance of service automation, network exposure management, application maintainability, resource monitoring and systematic troubleshooting.

## Future Improvements

- Customizable website shortcuts.
- Multiple wallpaper themes.
- Additional environmental effects.
- Automated installation script.
- Formal browser performance benchmarking.
- Cross-browser compatibility testing.
- Improved accessibility.

## Project Credits

The application was developed with AI-assisted coding and troubleshooting.

The background artwork was AI-generated.

Deployment, configuration, local testing and technical documentation were completed as part of a hands-on IT portfolio project.

## Author

William Salvador

IT and Cybersecurity Portfolio Project
