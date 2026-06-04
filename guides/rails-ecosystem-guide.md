# 💎 Ruby on Rails Ecosystem — Quick Start Guide

## Stack Rails Modern yang Direkomendasikan (2025-2026)

```
Framework:  Rails 8 (latest)
Database:   PostgreSQL
CSS:        TailwindCSS
JavaScript: Stimulus + Turbo (Hotwire)
Auth:       Devise atau Rodauth
Payments:   Pay gem (Stripe)
Admin:      Madmin
Pagination: Pagy
File Upload:Active Storage + S3
Background: Sidekiq
Deployment: Fly.io atau Heroku
```

---

## Quick Start dengan SpeedRail

**Source**: [`azizaeffendi/speedrail`](https://github.com/azizaeffendi/speedrail)

```bash
# Clone template
git clone https://github.com/azizaeffendi/speedrail.git myapp
cd myapp

# Setup
bundle install
yarn install
rails db:create db:migrate db:seed

# Jalankan
bin/dev
```

**Yang sudah ada:**
- ✅ Devise authentication
- ✅ Stripe billing integration
- ✅ TailwindCSS
- ✅ Admin panel
- ✅ Email templates

---

## Payments dengan Pay Gem

**Source**: [`azizaeffendi/pay`](https://github.com/azizaeffendi/pay)

```ruby
# Gemfile
gem 'pay', '~> 7.0'
gem 'stripe'

# Terminal
bundle install
rails pay:install:migrations
rails db:migrate
```

```ruby
# app/models/user.rb
class User < ApplicationRecord
  pay_customer
end

# Controller
def create_subscription
  current_user.payment_processor.subscribe(plan: "price_1234")
end

def portal
  redirect_to current_user.payment_processor.billing_portal_url(
    return_url: root_url
  )
end
```

---

## Pagy untuk Pagination

**Source**: [`azizaeffendi/pagy`](https://github.com/azizaeffendi/pagy)

```ruby
# Gemfile
gem 'pagy'

# application_controller.rb
include Pagy::Backend

# application_helper.rb
include Pagy::Frontend

# Controller
def index
  @pagy, @products = pagy(Product.all, limit: 20)
end
```

```erb
<%# View %>
<%= render partial: "pagy/nav", locals: { pagy: @pagy } %>
```

---

## Ruby OpenAI Integration

**Source**: [`azizaeffendi/ruby-openai`](https://github.com/azizaeffendi/ruby-openai)

```ruby
# Gemfile
gem 'ruby-openai'

# Initializer
OpenAI.configure do |config|
  config.access_token = ENV["OPENAI_API_KEY"]
end

# Usage
client = OpenAI::Client.new

# Chat
response = client.chat(
  parameters: {
    model: "gpt-4o",
    messages: [{ role: "user", content: "Generate product description for: #{product.name}" }],
    max_tokens: 500
  }
)

# Streaming
client.chat(
  parameters: {
    model: "gpt-4o",
    messages: [{ role: "user", content: prompt }],
    stream: proc { |chunk, _bytesize| print chunk.dig("choices", 0, "delta", "content") }
  }
)
```

---

## Complete SaaS Stack in 30 Minutes

```bash
# 1. Create app
rails new mysaas -d postgresql --css tailwind

# 2. Add gems
bundle add devise pay stripe pagy madmin

# 3. Setup auth
rails generate devise:install
rails generate devise User

# 4. Setup payments
rails pay:install:migrations

# 5. Setup admin
rails generate madmin:install

# 6. Migrate
rails db:migrate

# 7. Start
bin/dev
```

**Result**: SaaS app dengan auth, payments, dan admin dalam 30 menit! 🚀