# rdt-client Manual Download

Real-Debrid Torrent Client with manual download control feature.

## Overview

This is a custom version of rdt-client that gives you full control over when torrents are downloaded to your local storage. Instead of automatically downloading every torrent that finishes on your debrid provider, you can review and manually trigger downloads only for the content you want.

## Key Features

- **Manual Download Control** - Torrents show "Ready to Download" status with a button to start download when you're ready
- **Multiple Debrid Providers** - Supports Real-Debrid, AllDebrid, Premiumize, TorBox, and DebridLink
- **Sonarr/Radarr/Lidarr Compatible** - Works seamlessly via qBittorrent API emulation
- **Clean Web Interface** - Modern UI accessible on port 6500
- **Bulk Operations** - Download multiple torrents at once
- **Multi-Platform** - Supports AMD64 and ARM64 architectures

## How It Works

1. Add torrents via web UI or through Sonarr/Radarr
2. Torrents are sent to your debrid provider for instant caching
3. Once cached, torrents show "Ready to Download" status
4. Click "Start Download" when you want to download to local storage
5. Files are downloaded to your configured download path

## Initial Setup

After installation:

1. Access the web UI at `http://TRUENAS_IP:6500`
2. Set your username and password (saved for future logins)
3. Navigate to **Settings**
4. Configure your debrid provider:
   - Add your API key
   - Set download path to `/data/downloads`
   - Set mapped path to your TrueNAS path (e.g., `/mnt/pool/downloads`)
5. **Important:** Disable "Automatic downloads" to enable manual mode
6. Save settings

## Configuration

### Required Settings

- **Downloads Directory** - Where files will be downloaded (e.g., `/mnt/pool/downloads`)
- **Database Directory** - Where settings and database are stored (e.g., `/mnt/pool/appdata/rdt-client`)

### Optional Settings

- **Service Type** - LoadBalancer (recommended), NodePort, or ClusterIP
- **Port** - Default 6500
- **Log Level** - Warning (default), Error, Information, or Debug
- **Resource Limits** - CPU and memory limits for the container

## Integration with Sonarr/Radarr

1. In Sonarr/Radarr, go to **Settings** → **Download Clients**
2. Click **Add** → **qBittorrent**
3. Configure:
   - **Host:** Your TrueNAS IP or service name
   - **Port:** `6500`
   - **Username/Password:** Your rdt-client credentials
   - **Category:** `sonarr` or `radarr`
4. Test connection and save

## Storage Requirements

- **Database:** ~100MB (stores settings and torrent metadata)
- **Downloads:** Variable - depends on your content

**Recommendation:** Use a dedicated dataset for downloads with plenty of space.

## Performance

- **CPU:** Low usage, typically 5-10% during downloads
- **Memory:** ~256MB-512MB depending on active downloads
- **Network:** Depends on your debrid provider and download speed settings

## Support

- **GitHub Repository:** https://github.com/erix/rdt-client
- **Docker Hub:** https://hub.docker.com/r/erix12/rdt-client-manual-download
- **Original Project:** https://github.com/rogerfar/rdt-client

## License

This custom version follows the same license as the original rdt-client project.
