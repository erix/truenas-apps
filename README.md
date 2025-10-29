# TrueNAS SCALE Custom Apps Catalog

Custom TrueNAS SCALE applications catalog.

## Apps

### rdt-client-manual-download

Real-Debrid Torrent Client with manual download feature.

**Features:**
- Manual download control - decide when to download each torrent
- Works with Real-Debrid, AllDebrid, Premiumize, TorBox, DebridLink
- Compatible with Sonarr/Radarr/Lidarr via qBittorrent API emulation
- Clean web UI on port 6500
- Multi-architecture support (AMD64, ARM64)

**Docker Image:** `erix12/rdt-client-manual-download:latest`

**GitHub:** https://github.com/erix/rdt-client

## Installation

### Add this catalog to TrueNAS SCALE

1. Open TrueNAS SCALE web interface
2. Navigate to **Apps** → **Manage Catalogs**
3. Click **Add Catalog**
4. Configure:
   - **Name:** `custom-apps` (or any name you prefer)
   - **Repository:** `https://github.com/YOUR_USERNAME/truenas-apps`
   - **Branch:** `main`
   - **Preferred Trains:** `charts`
5. Click **Save**
6. Wait for catalog to sync (1-2 minutes)

### Install apps from this catalog

1. Navigate to **Apps** → **Discover Apps**
2. Filter by your catalog name
3. Find the app you want to install
4. Click **Install**
5. Configure settings
6. Click **Install** to deploy

## Updating Apps

When new versions are released:

1. Navigate to **Apps** → **Installed**
2. Find the app
3. Click the menu (⋮) → **Update**
4. Select the new version
5. Click **Update**

## Support

For issues with apps in this catalog:
- rdt-client: https://github.com/erix/rdt-client/issues

For TrueNAS SCALE issues:
- https://www.truenas.com/community/

## Repository Structure

```
truenas-apps/
├── README.md                           # This file
└── charts/                             # Helm charts directory
    └── rdt-client-manual-download/     # App directory
        ├── Chart.yaml                  # Chart metadata
        ├── values.yaml                 # Default values
        ├── README.md                   # App documentation
        ├── app-readme.md               # TrueNAS UI description
        ├── questions.yaml              # TrueNAS UI form
        └── templates/                  # Kubernetes templates
            ├── deployment.yaml
            ├── service.yaml
            ├── pvc.yaml
            ├── ingress.yaml
            └── _helpers.tpl
```

## Contributing

To add apps to this catalog:

1. Fork this repository
2. Add your Helm chart to `charts/`
3. Update this README
4. Submit a pull request

Each app should follow the TrueNAS SCALE app structure with proper Chart.yaml and optional questions.yaml for UI forms.
