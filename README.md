# Media Download Manager

An IDM-equivalent (Internet Download Manager) service built for the Home Media Manager ecosystem, supporting both **torrent downloads** and **regular HTTP/HTTPS downloads** in an optimized, unified manner.

This service acts as the core download engine used internally by **Media Downloader**'s download pipelines, while also providing queue and transfer management.

## Tech Stack

- **Backend:** Node.js with TypeScript
- **Frontend:** React.js with TypeScript (status/queue dashboard, if exposed)

## Planned Features

- **Unified Download Engine:** Handle both torrent/magnet downloads and regular direct file downloads through a single service.
- **Optimized Transfers:**
  - Multi-connection / segmented downloading for regular HTTP/HTTPS files.
  - Optimized peer/piece handling and bandwidth management for torrents.
- **Queue & Concurrency Management:** Pause, resume, cancel, prioritize, and schedule downloads.
- **Progress & Speed Telemetry:** Real-time download speed, ETA, progress percentage, and error/retry reporting for consumer apps like **Media Downloader**.
- **Storage Target Routing:** Save completed downloads to configured server storage paths/drives.
- **Internal API:** Clean API/IPC interface for **Media Downloader** pipelines to submit, monitor, and control download jobs.

## Part of Home Media Manager

This repository is a connected app submodule of the [Home Media Manager](https://github.com/09satishgs/home-media-manager) gateway repository.
