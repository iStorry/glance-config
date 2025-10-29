# Glance Dashboard (Configuration)

A self-hosted dashboard application that provides a customizable homepage with various widgets including weather, calendar, bookmarks, search, and system monitoring.

## Features

This configuration includes the following widgets:
- 🌤️ **Weather** - Current weather for Nagoya, Japan
- 📅 **Calendar** - Calendar integration
- 🕒 **Clock** - Time display
- 🔖 **Bookmarks** - Quick access to favorite sites
- 🔍 **Search** - Google search with custom bangs
- 📺 **YouTube** - YouTube integration
- 🎮 **Twitch** - Twitch streams
- ✅ **Todo** - Task management
- 🖥️ **Server** - Server monitoring
- 📊 **Monitor** - System monitoring
- 🐳 **Docker** - Docker container status

## Project Structure

```
.
├── docker-compose.yml          # Docker Compose configuration
├── README.md                   # This file
└── config/                     # Widget configurations
    ├── glance.yml             # Main dashboard layout
    ├── bookmarks.yml          # Bookmark widget config
    ├── calendar.yml           # Calendar widget config
    ├── clock.yml              # Clock widget config
    ├── docker.yml             # Docker widget config
    ├── monitor.yml            # System monitor config
    ├── reddit.yml             # Reddit widget config
    ├── search.yml             # Search widget config
    ├── server.yml             # Server monitor config
    ├── todo.yml               # Todo widget config
    ├── twitch.yml             # Twitch widget config
    ├── weather.yml            # Weather widget config
    └── youtube.yml            # YouTube widget config
```

## Quick Start

### Prerequisites
- Docker
- Docker Compose

### Installation

1. **Clone or download this project** (if not already done)
   ```bash
   cd ~/path/to/your/directory
   ```

2. **Start the application**
   ```bash
   docker compose up -d
   ```

3. **Access the dashboard**
   Open your browser and navigate to: http://localhost:8080

### Stopping the Application
```bash
docker compose down
```

## Configuration

### Main Layout
The main dashboard layout is defined in `config/glance.yml`. It uses a three-column layout:
- **Left column (small)**: Calendar, Weather, Twitch
- **Center column (full)**: Search, Bookmarks, YouTube
- **Right column (small)**: Clock, Todo, Server, Monitor

### Customizing Widgets

Each widget has its own configuration file in the `config/` directory. You can:

1. **Modify existing widgets** by editing their respective `.yml` files
2. **Enable/disable widgets** by commenting/uncommenting the `$include` lines in `glance.yml`
3. **Add new widgets** by creating new configuration files and including them in `glance.yml`

### Example Customizations

**Change weather location:**
Edit `config/weather.yml`:
```yaml
- type: weather
  location: Your City, Your Country
  units: metric  # or imperial
  hour-format: 24h  # or 12h
```

**Add custom bookmarks:**
Edit `config/bookmarks.yml` to include your favorite sites.

**Modify search bangs:**
Edit `config/search.yml` to add custom search shortcuts.

## Docker Configuration

The application runs in a Docker container with the following setup:
- **Image**: `glanceapp/glance`
- **Port**: 8080 (host) → 8080 (container)
- **Volumes**: 
  - `./config` → `/app/config` (widget configurations)
  - `./assets` → `/app/assets` (custom assets)

## Troubleshooting

### Container not starting
```bash
# Check container logs
docker compose logs glance

# Restart the container
docker compose restart glance
```

### Configuration changes not reflecting
```bash
# Restart the container after config changes
docker compose restart glance
```

### Port already in use
If port 8080 is already in use, modify the `docker-compose.yml` file:
```yaml
ports:
  - 8081:8080  # Change 8081 to any available port
```

## Useful Commands

```bash
# Start in background
docker compose up -d

# View logs
docker compose logs -f glance

# Stop the application
docker compose down

# Update to latest version
docker compose pull
docker compose up -d

# Check running containers
docker ps
```

## Official Documentation

For more advanced configuration options and widget types, visit the official Glance documentation:
https://github.com/glanceapp/glance

## License

This configuration is provided as-is. Glance itself is open-source software. Please refer to the official Glance repository for license information.