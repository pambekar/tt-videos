# TT Videos - TikTok Shop vs Amazon Price Comparison & AI Video Generator

A Ruby on Rails application that finds top-selling products on TikTok Shop, compares prices with Amazon, identifies deals where TikTok is cheaper, and automatically generates AI videos to promote these deals.

## Features

- **TikTok Shop Product Tracking** - Fetch trending and top-selling products
- **Amazon Price Comparison** - Match products and compare prices
- **Deal Detection** - Automatically identify products cheaper on TikTok Shop
- **AI Video Generation** - Create promotional videos for the best deals
- **Dashboard** - Track products, deals, and generated videos

## Tech Stack

- Ruby 3.2+ / Rails 7.1+
- PostgreSQL 15+
- Redis + Sidekiq (background jobs)
- TailwindCSS + Turbo/Stimulus (frontend)
- OpenAI/Claude (script generation)
- D-ID/Runway/HeyGen (video generation)

## Prerequisites

- Ruby 3.2+
- PostgreSQL 15+
- Redis
- Node.js 18+ (for asset compilation)
- API Keys (see Configuration)

## Setup

```bash
# Clone the repository
git clone <repo-url>
cd tt-videos

# Install dependencies
bundle install
yarn install

# Setup database
rails db:create db:migrate db:seed

# Configure environment variables
cp .env.example .env
# Edit .env with your API credentials

# Start the server
bin/dev
```

## Configuration

Create a `.env` file with the following:

```env
# TikTok Shop API
TIKTOK_CLIENT_KEY=your_client_key
TIKTOK_CLIENT_SECRET=your_client_secret

# Amazon PA-API
AMAZON_ACCESS_KEY=your_access_key
AMAZON_SECRET_KEY=your_secret_key
AMAZON_PARTNER_TAG=your_partner_tag

# OpenAI (for script generation)
OPENAI_API_KEY=your_api_key

# Video Generation (choose one)
DID_API_KEY=your_d_id_key
# RUNWAY_API_KEY=your_runway_key
# HEYGEN_API_KEY=your_heygen_key

# AWS S3 (for video storage)
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
AWS_BUCKET=your_bucket_name
AWS_REGION=us-east-1
```

## Background Jobs

Start Sidekiq for background processing:

```bash
bundle exec sidekiq
```

Jobs run on schedules:
- TikTok product fetching: Every 6 hours
- Price refresh: Every 4 hours
- Video generation: On-demand or when deals > 20% savings

## Usage

1. **Dashboard** - View overall stats and recent activity
2. **Products** - Browse all tracked products
3. **Deals** - View products where TikTok Shop is cheaper than Amazon
4. **Videos** - Manage and download generated promotional videos
5. **Settings** - Configure API keys and preferences

## API Endpoints

```
GET  /api/v1/deals          - List current deals
GET  /api/v1/products       - List all products
POST /api/v1/videos/generate - Trigger video generation
```

## Architecture

See [PLANNING.md](./PLANNING.md) for detailed architecture documentation.

## Development

```bash
# Run tests
bundle exec rspec

# Run linter
bundle exec rubocop

# Generate ERD diagram
bundle exec rake erd:generate
```

## Deployment

```bash
# Build Docker image
docker build -t tt-videos .

# Deploy to production
docker-compose -f docker-compose.prod.yml up -d
```

## License

Proprietary - All rights reserved



