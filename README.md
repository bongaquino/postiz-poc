# Postiz POC - Local Setup

## What is this?
A self-hosted proof of concept for **Postiz** (v2.21.6) — an open-source social media scheduling and automation platform. Alternative to Sociaize, Buffer, and Hootsuite.

## Stack
- Postiz App (ghcr.io/gitroomhq/postiz-app:latest)
- PostgreSQL 17
- Redis 7.2
- Temporal (workflow engine)
- Elasticsearch
- Spotlight (Sentry)

## Prerequisites
- Docker Desktop
- Git

## Quick Start

### 1. Clone Postiz
```bash
git clone https://github.com/gitroomhq/postiz-app.git
cd postiz-app
```

### 2. Setup Environment
```bash
cp .env.example .env
# Edit .env with your config
```

### 3. Run
```bash
docker compose up -d
```

### 4. Open Browser
http://localhost:4007

## Ports
| Service | Port |
|---------|------|
| Postiz UI | 4007 |
| Temporal UI | 8080 |
| Spotlight | 8969 |

## Features Tested
- [x] Local deployment via Docker
- [ ] LinkedIn integration
- [ ] Twitter/X integration
- [ ] Instagram integration
- [ ] AI post generation
- [ ] Scheduling posts
- [ ] Analytics

## Notes
- Default port is 4007 (not 4200)
- Create account locally with any email/password
- Google OAuth requires additional configuration

## Resources
- [Postiz GitHub](https://github.com/gitroomhq/postiz-app)
- [Postiz Docs](https://docs.postiz.com)
