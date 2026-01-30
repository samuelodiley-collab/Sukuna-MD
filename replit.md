# HINATA MD - WhatsApp Bot

## Overview

HINATA MD is a WhatsApp bot built using the Baileys library, featuring a Telegram bridge for remote management and pairing. The bot provides media tools, command handling, and integrates with various external APIs for content downloading and processing.

The project consists of a main WhatsApp bot application with an Express web server for dashboard/QR code display, and a Telegram bot that allows users to pair their WhatsApp account and check bot status remotely.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Bot Framework
- **WhatsApp Integration**: Uses `@whiskeysockets/baileys` (custom fork from RILLYZY/bails) for WhatsApp Web API connection
- **Telegram Bridge**: Telegraf library provides remote bot management, QR code sharing, and phone number pairing via Telegram commands
- **Web Server**: Express.js serves a dashboard and handles HTTP requests on port 5000

### Command Handler Pattern
- Commands are processed through a switch-case pattern in `case.js`
- The handler receives message context, command, arguments, and group metadata
- Supports both prefix and no-prefix command modes (configurable)

### Media Processing
- Uses `ffmpeg` for video/image conversion (WebP stickers, video processing)
- `sharp` library for image manipulation
- Custom utility functions in `library/utils.js` for file writing and media conversion

### Session Management
- WhatsApp session credentials stored in `session/creds.json`
- Session directory configurable via `config.js`
- Supports both QR code scanning and phone number pairing methods

### Configuration
- Centralized config in `config.js` with bot name, owner details, and feature flags
- Environment variable `TELEGRAM_BOT_TOKEN` required for Telegram bridge functionality

## External Dependencies

### Third-Party APIs & Services
- **Telegram Bot API**: Remote management and pairing interface (requires `TELEGRAM_BOT_TOKEN` env var)
- **WhatsApp Web**: Core messaging platform via Baileys library
- **api-dylux**: External API for various bot features
- **btch-downloader**: Instagram and other platform content downloading
- **yt-search**: YouTube video search functionality

### System Requirements
- **FFmpeg**: Required for media conversion (stickers, video processing)
- **Node.js**: Runtime environment

### Key npm Packages
- `@whiskeysockets/baileys`: WhatsApp Web API client
- `telegraf`: Telegram bot framework
- `express`: Web server for dashboard
- `qrcode`: QR code generation for pairing
- `sharp`: Image processing
- `fluent-ffmpeg`: FFmpeg wrapper for media processing
- `axios` / `node-fetch`: HTTP clients for API requests
- `pino`: Logging library