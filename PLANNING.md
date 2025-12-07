# TikTok Shop vs Amazon Price Comparison & AI Video Generator

## Project Overview

A Ruby on Rails application that:
1. Fetches top-selling products from TikTok Shop
2. Compares prices with Amazon
3. Identifies products where TikTok is cheaper
4. Generates AI videos promoting these deals

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Rails Application                             │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │   Product   │  │    Price    │  │  AI Video   │  │    Admin    │ │
│  │   Scraper   │  │  Comparator │  │  Generator  │  │  Dashboard  │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘ │
│         │                │                │                │        │
│  ┌──────▼──────────────────────────────────────────────────▼──────┐ │
│  │                     Background Jobs (Sidekiq)                   │ │
│  └─────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │                      PostgreSQL Database                         │ │
│  └─────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  TikTok Shop │      │    Amazon    │      │   AI Video   │
│     APIs     │      │  Product API │      │   Services   │
└──────────────┘      └──────────────┘      └──────────────┘
```

---

## Phase 1: Data Collection

### 1.1 TikTok Shop Product Fetching

**Challenge:** TikTok Shop does not have a public API for product data.

**Solutions (in order of preference):**

1. **TikTok Shop Affiliate API** (Recommended)
   - Requires application as a TikTok Shop affiliate
   - Provides access to product catalog, trending products, prices
   - Rate limits apply
   - Endpoint: `https://open.tiktokapis.com/`

2. **Third-Party APIs**
   - [RapidAPI TikTok APIs](https://rapidapi.com/collection/tiktok-apis) - Various unofficial APIs
   - [Scraping services](https://apify.com/tiktok) - Apify, ScrapingBee

3. **Web Scraping** (Fallback)
   - Use Selenium/Playwright with headless browser
   - Scrape `shop.tiktok.com` or in-app product pages
   - Handle anti-bot measures, CAPTCHAs
   - Respect rate limits and robots.txt

**Data to Capture:**
- Product ID/SKU
- Product name
- Description
- Price (current, original, discount %)
- Images
- Category
- Sales count/rank
- Seller information
- Reviews/ratings

### 1.2 Amazon Product Matching & Pricing

**Solutions:**

1. **Amazon Product Advertising API (PA-API 5.0)** (Recommended)
   - Requires Amazon Associates account
   - Search by keyword, ASIN, or barcode
   - Access to pricing, product details
   - 1 request/second rate limit (can be increased)
   - Endpoint: `webservices.amazon.com`

2. **Third-Party APIs**
   - [Rainforest API](https://www.rainforestapi.com/) - Real-time Amazon data
   - [Keepa API](https://keepa.com/#!) - Price history and tracking
   - [Zinc API](https://zinc.io/) - Amazon product data

3. **Web Scraping** (Fallback)
   - Use ScrapingBee, Bright Data, or similar proxy services
   - Handle Amazon's anti-scraping measures

**Matching Strategy:**
- UPC/EAN barcode matching (most accurate)
- Product name + brand fuzzy matching
- Image similarity matching (using ML)
- Manual review for uncertain matches

---

## Phase 2: Data Models

### Database Schema

```ruby
# Products - Master product record
create_table :products do |t|
  t.string :name, null: false
  t.text :description
  t.string :brand
  t.string :upc
  t.string :ean
  t.string :category
  t.string :subcategory
  t.json :images
  t.timestamps
end

# TikTok Shop Listings
create_table :tiktok_listings do |t|
  t.references :product, foreign_key: true
  t.string :tiktok_product_id, null: false
  t.string :tiktok_url
  t.decimal :current_price, precision: 10, scale: 2
  t.decimal :original_price, precision: 10, scale: 2
  t.integer :discount_percentage
  t.integer :sales_count
  t.integer :sales_rank
  t.float :rating
  t.integer :review_count
  t.string :seller_name
  t.string :seller_id
  t.datetime :last_fetched_at
  t.timestamps
  
  t.index :tiktok_product_id, unique: true
  t.index :sales_rank
end

# Amazon Listings
create_table :amazon_listings do |t|
  t.references :product, foreign_key: true
  t.string :asin, null: false
  t.string :amazon_url
  t.decimal :current_price, precision: 10, scale: 2
  t.decimal :list_price, precision: 10, scale: 2
  t.string :availability
  t.float :rating
  t.integer :review_count
  t.string :seller_name
  t.boolean :prime_eligible, default: false
  t.datetime :last_fetched_at
  t.timestamps
  
  t.index :asin, unique: true
end

# Price Comparisons
create_table :price_comparisons do |t|
  t.references :product, foreign_key: true
  t.references :tiktok_listing, foreign_key: true
  t.references :amazon_listing, foreign_key: true
  t.decimal :tiktok_price, precision: 10, scale: 2
  t.decimal :amazon_price, precision: 10, scale: 2
  t.decimal :price_difference, precision: 10, scale: 2
  t.decimal :savings_percentage, precision: 5, scale: 2
  t.string :cheaper_on # 'tiktok' or 'amazon'
  t.integer :match_confidence # 0-100
  t.datetime :compared_at
  t.timestamps
  
  t.index :cheaper_on
  t.index :savings_percentage
end

# Price History (for tracking changes)
create_table :price_histories do |t|
  t.string :listable_type
  t.bigint :listable_id
  t.decimal :price, precision: 10, scale: 2
  t.datetime :recorded_at
  t.timestamps
  
  t.index [:listable_type, :listable_id]
end

# Generated Videos
create_table :videos do |t|
  t.references :price_comparison, foreign_key: true
  t.string :title
  t.text :script
  t.string :status # pending, generating, completed, failed
  t.string :video_url
  t.string :thumbnail_url
  t.integer :duration_seconds
  t.string :style # short-form, comparison, review
  t.json :metadata
  t.datetime :generated_at
  t.timestamps
  
  t.index :status
end

# Video Templates
create_table :video_templates do |t|
  t.string :name, null: false
  t.text :description
  t.text :script_template
  t.json :settings
  t.boolean :active, default: true
  t.timestamps
end
```

---

## Phase 3: Background Jobs

### Job Structure (Sidekiq)

```ruby
# 1. Fetch TikTok trending products
class TiktokTrendingFetcherJob < ApplicationJob
  queue_as :scrapers
  
  def perform(category = nil)
    # Fetch top 100 products from TikTok Shop
    # Create/update TiktokListing records
    # Schedule matching jobs
  end
end

# 2. Match products to Amazon
class AmazonMatcherJob < ApplicationJob
  queue_as :matchers
  
  def perform(tiktok_listing_id)
    # Find matching Amazon product
    # Create/update AmazonListing
    # Create PriceComparison
  end
end

# 3. Refresh prices periodically
class PriceRefresherJob < ApplicationJob
  queue_as :scrapers
  
  def perform
    # Update prices for active comparisons
    # Track price history
  end
end

# 4. Generate AI video for good deals
class VideoGeneratorJob < ApplicationJob
  queue_as :videos
  
  def perform(price_comparison_id)
    # Generate script
    # Call AI video API
    # Save video record
  end
end

# Scheduled jobs (using sidekiq-cron or whenever gem)
# - TiktokTrendingFetcherJob: Every 6 hours
# - PriceRefresherJob: Every 4 hours
# - Auto-generate videos for new deals > 20% savings
```

---

## Phase 4: AI Video Generation

### Video Generation Services

1. **Runway ML** (Recommended for quality)
   - Gen-2/Gen-3 video generation
   - API available
   - High quality, realistic videos
   - Cost: ~$0.05/second of video

2. **D-ID** (Best for talking avatar videos)
   - Create videos with AI presenters
   - Text-to-video with avatars
   - Good for product reviews/comparisons
   - API: `api.d-id.com`

3. **HeyGen** (Alternative for avatars)
   - AI spokesperson videos
   - Template-based generation
   - API available

4. **Synthesia** (Enterprise option)
   - Professional AI avatars
   - Multi-language support
   - Higher cost, higher quality

5. **Pictory AI** (Script-to-video)
   - Turn text scripts into videos
   - Stock footage + AI voiceover
   - Good for quick content

### Video Types to Generate

1. **Quick Comparison (15-30 seconds)**
   - Show product image
   - Display TikTok vs Amazon price
   - Highlight savings
   - Call-to-action

2. **Deal Alert (30-60 seconds)**
   - Product overview
   - Price breakdown
   - Value proposition
   - Where to buy

3. **Review Style (1-2 minutes)**
   - Detailed product info
   - Price comparison
   - Pros/cons
   - Recommendation

### Script Generation (GPT-4/Claude)

```ruby
class VideoScriptGenerator
  TEMPLATES = {
    quick_comparison: <<~SCRIPT,
      [HOOK - 2 seconds]
      "This {product_name} is {savings_percentage}% cheaper on TikTok Shop!"
      
      [COMPARISON - 5 seconds]
      Show side-by-side prices:
      - Amazon: ${amazon_price}
      - TikTok Shop: ${tiktok_price}
      
      [VALUE PROP - 3 seconds]
      "That's ${price_difference} in savings!"
      
      [CTA - 2 seconds]
      "Link in bio to grab this deal!"
    SCRIPT
    # ... more templates
  }
end
```

---

## Phase 5: Web Interface

### Pages & Features

1. **Dashboard**
   - Total products tracked
   - Active deals count
   - Videos generated today
   - Top savings chart

2. **Products Index**
   - Filterable/sortable table
   - Quick view of prices on both platforms
   - Status indicators (matched, pending, no match)

3. **Deals Page**
   - Products where TikTok < Amazon
   - Sort by savings %, amount, category
   - Filter by category, price range
   - "Generate Video" button

4. **Videos Page**
   - Generated videos gallery
   - Download/share options
   - Status tracking (pending, completed, failed)
   - Regenerate option

5. **Settings**
   - API credentials
   - Video preferences
   - Notification settings
   - Scraping schedule

---

## Phase 6: Tech Stack

### Core
- **Ruby**: 3.2+
- **Rails**: 7.1+
- **PostgreSQL**: 15+ (with jsonb support)
- **Redis**: For Sidekiq and caching

### Gems
```ruby
# Gemfile

# Core
gem 'rails', '~> 7.1'
gem 'pg'
gem 'redis'
gem 'sidekiq'
gem 'sidekiq-cron'

# API Clients
gem 'httparty' # or faraday
gem 'aws-sdk-paapi5' # Amazon PA-API (unofficial)
gem 'oauth2' # For TikTok API auth

# Scraping (if needed)
gem 'ferrum' # Headless Chrome
gem 'nokogiri'
gem 'mechanize'

# AI/ML
gem 'ruby-openai' # For script generation
gem 'anthropic' # Claude API

# Background Jobs
gem 'sidekiq'
gem 'sidekiq-scheduler'

# Frontend
gem 'turbo-rails'
gem 'stimulus-rails'
gem 'tailwindcss-rails'
gem 'chartkick' # For dashboard charts

# Utilities
gem 'pagy' # Pagination
gem 'ransack' # Search/filter
gem 'friendly_id' # Slugs
gem 'image_processing' # Image handling
gem 'aws-sdk-s3' # File storage

# Development
gem 'dotenv-rails'
gem 'pry-rails'
gem 'better_errors'

# Testing
gem 'rspec-rails'
gem 'factory_bot_rails'
gem 'vcr' # Record HTTP interactions
gem 'webmock'
```

---

## Phase 7: Implementation Roadmap

### Sprint 1: Foundation (Week 1-2)
- [ ] Rails app setup with PostgreSQL
- [ ] Database migrations
- [ ] Basic models with validations
- [ ] Sidekiq configuration
- [ ] Admin authentication (Devise)

### Sprint 2: TikTok Integration (Week 3-4)
- [ ] TikTok API client service
- [ ] Product fetching job
- [ ] Category-based scraping
- [ ] Data normalization
- [ ] Error handling & retries

### Sprint 3: Amazon Integration (Week 5-6)
- [ ] Amazon PA-API client
- [ ] Product matching algorithm
- [ ] Fuzzy name matching
- [ ] UPC/barcode matching
- [ ] Confidence scoring

### Sprint 4: Price Comparison Engine (Week 7)
- [ ] Price comparison service
- [ ] Deal detection logic
- [ ] Price history tracking
- [ ] Notification system for hot deals

### Sprint 5: AI Video Generation (Week 8-9)
- [ ] OpenAI/Claude integration for scripts
- [ ] Video API integration (D-ID/Runway)
- [ ] Template system
- [ ] Video storage (S3)
- [ ] Generation queue

### Sprint 6: Web Interface (Week 10-11)
- [ ] Dashboard with Chartkick
- [ ] Products CRUD
- [ ] Deals listing with filters
- [ ] Video gallery
- [ ] Settings page

### Sprint 7: Polish & Deploy (Week 12)
- [ ] Error monitoring (Sentry)
- [ ] Performance optimization
- [ ] Rate limit handling
- [ ] Docker configuration
- [ ] Deploy to production

---

## API Credentials Needed

| Service | Purpose | How to Get |
|---------|---------|------------|
| TikTok Shop Affiliate API | Product data | Apply at affiliate.tiktok.com |
| Amazon PA-API | Amazon prices | Amazon Associates Program |
| OpenAI API | Script generation | platform.openai.com |
| D-ID / Runway / HeyGen | Video generation | Respective platforms |
| AWS S3 | File storage | AWS Console |
| Sentry | Error tracking | sentry.io |

---

## Cost Estimates (Monthly)

| Service | Estimated Usage | Cost |
|---------|-----------------|------|
| Server (Render/Railway) | Basic tier | $20-50 |
| PostgreSQL (Managed) | 10GB | $15-30 |
| Redis (Managed) | 1GB | $10-20 |
| Amazon PA-API | Free tier | $0 |
| OpenAI API | ~100K tokens | $5-10 |
| Video Generation | ~50 videos | $50-150 |
| S3 Storage | 50GB | $2-5 |
| **Total** | | **$100-265/month** |

---

## Risk Mitigation

### Technical Risks
1. **TikTok blocks scraping** → Use rotating proxies, respect rate limits
2. **Product matching accuracy** → Implement confidence scores, manual review queue
3. **Video API downtime** → Queue system with retries, multiple provider fallback
4. **Cost overruns on video** → Set daily/weekly generation limits

### Legal Considerations
1. Check TikTok Shop ToS for data usage
2. Amazon PA-API requires price attribution
3. Affiliate disclosure requirements
4. Video content must not be misleading

---

## Next Steps

1. **Create Rails application** with initial setup
2. **Set up database** and run migrations
3. **Implement TikTok fetching** (start with affiliate API or approved scraping)
4. **Add Amazon matching** with PA-API
5. **Build comparison engine** with deal detection
6. **Integrate AI video generation**
7. **Create web interface**
8. **Deploy and monitor**

---

## File Structure

```
app/
├── controllers/
│   ├── admin/
│   │   ├── dashboard_controller.rb
│   │   ├── products_controller.rb
│   │   ├── deals_controller.rb
│   │   └── videos_controller.rb
│   └── api/
│       └── v1/
│           └── webhooks_controller.rb
├── models/
│   ├── product.rb
│   ├── tiktok_listing.rb
│   ├── amazon_listing.rb
│   ├── price_comparison.rb
│   ├── price_history.rb
│   ├── video.rb
│   └── video_template.rb
├── services/
│   ├── tiktok/
│   │   ├── api_client.rb
│   │   ├── product_fetcher.rb
│   │   └── trend_analyzer.rb
│   ├── amazon/
│   │   ├── api_client.rb
│   │   ├── product_searcher.rb
│   │   └── product_matcher.rb
│   ├── comparison/
│   │   ├── price_comparator.rb
│   │   └── deal_detector.rb
│   └── video/
│       ├── script_generator.rb
│       ├── video_generator.rb
│       └── providers/
│           ├── d_id_provider.rb
│           ├── runway_provider.rb
│           └── heygen_provider.rb
├── jobs/
│   ├── tiktok_trending_fetcher_job.rb
│   ├── amazon_matcher_job.rb
│   ├── price_refresher_job.rb
│   └── video_generator_job.rb
└── views/
    └── admin/
        ├── dashboard/
        ├── products/
        ├── deals/
        └── videos/
```

---

*This plan provides a comprehensive roadmap for building the TikTok Shop vs Amazon price comparison app with AI video generation in Ruby on Rails.*
