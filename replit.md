# Yamtrack - Media Tracking Application

## Overview
Yamtrack is a self-hosted media tracker for movies, TV shows, anime, manga, video games, books, and comics. This Django-based application has been successfully configured for the Replit environment.

## Recent Changes (September 25, 2025)
- ✅ Installed Python 3.11 and all required dependencies
- ✅ Configured Redis for caching and Celery task management
- ✅ Set up environment variables and Django configuration
- ✅ Successfully ran all database migrations
- ✅ Configured Django development server to run on 0.0.0.0:5000
- ✅ Set up workflow for automatic Django server startup
- ✅ Created superuser account (admin/admin@example.com/admin)
- ✅ Configured deployment settings for production

## Project Architecture
- **Framework**: Django 5.2.2
- **Database**: SQLite (default) with PostgreSQL support available
- **Cache/Task Queue**: Redis + Celery for background tasks
- **Frontend**: Django templates with TailwindCSS, AlpineJS, HTMX
- **Authentication**: Django Allauth with social provider support
- **APIs**: Integration with TMDB, MAL, IGDB, Steam, and other media APIs

## Key Features
- Multi-media tracking (movies, TV, anime, manga, games, books, comics)
- Episode tracking for TV series
- Personal lists and statistics
- Calendar integration for upcoming releases
- Import/export functionality from popular platforms
- Webhook integration with Jellyfin, Plex, and Emby

## Development Setup
- **Server**: Runs on 0.0.0.0:5000 via Django runserver
- **Environment**: DEBUG=True for development
- **Admin Access**: Username: admin, Password: admin
- **Database**: Located at src/db/db.sqlite3

## Deployment Configuration
- **Target**: VM deployment (stateful application)
- **Build**: Installs Python dependencies
- **Run**: Uses Gunicorn with 4 workers on port 5000
- **Database**: Automatic migrations and static file collection

## File Structure
- `src/` - Main Django application directory
- `src/config/` - Django project settings and configuration
- `src/app/` - Core media tracking application
- `src/users/` - User management and authentication
- `src/events/` - Calendar and notification system
- `src/lists/` - Custom lists functionality
- `src/integrations/` - External API integrations and webhooks
- `static/` - CSS, JavaScript, and media files
- `templates/` - Django HTML templates

## User Preferences
- Development server configuration allows all hosts (proxy-friendly)
- Uses environment variables for configuration management
- Maintains existing project structure and conventions
- Includes comprehensive test suite for quality assurance