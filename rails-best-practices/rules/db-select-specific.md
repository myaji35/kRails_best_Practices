---
title: Use Select to Fetch Only Needed Columns
impact: CRITICAL
impactDescription: 50-90% memory reduction, faster queries
tags: database, activerecord, performance, memory
---

## Use Select to Fetch Only Needed Columns

Fetch only the columns you need instead of loading entire records. This significantly reduces memory usage and speeds up queries, especially for tables with many columns or large text/blob fields.

**Why it matters:** Loading unnecessary data wastes memory and network bandwidth. A User model with 20 columns where you only need `id` and `name` loads 18 unnecessary columns.

**Incorrect (loads all columns):**

```ruby
# Loads all columns from users table
users = User.all
users.each do |user|
  puts user.name  # Only using name, but loaded everything
end

# In a large table with text/blob columns, this can use 10x more memory
posts = Post.where(published: true)
posts.map(&:title)  # Loaded content, images, metadata unnecessarily
```

**Correct (loads only needed columns):**

```ruby
# Only loads id and name columns
users = User.select(:id, :name)
users.each do |user|
  puts user.name
end

# Much more efficient for large datasets
posts = Post.where(published: true).select(:id, :title, :created_at)
posts.map(&:title)

# For single attribute, use pluck (even better)
titles = Post.where(published: true).pluck(:title)
```

**Performance Impact:**

```ruby
# Benchmark example
# Without select: 450MB memory, 2.3s
User.all.map(&:email)

# With select: 45MB memory, 0.8s (10x less memory, 3x faster)
User.select(:email).map(&:email)

# With pluck: 30MB memory, 0.5s (best for single attribute)
User.pluck(:email)
```

**When to use:**
- ✅ When you only need specific columns
- ✅ When dealing with large text/blob columns
- ✅ In API responses where you serialize specific fields
- ✅ In background jobs processing large datasets

**When NOT to use:**
- ❌ When you need most/all columns anyway
- ❌ When you'll update the record (need all columns for callbacks)

**Additional Tips:**

```ruby
# Combine with other query methods
recent_posts = Post
  .where('created_at > ?', 1.week.ago)
  .select(:id, :title, :author_id)
  .order(created_at: :desc)
  .limit(10)

# Use in associations
class User < ApplicationRecord
  has_many :posts
  has_many :post_titles, -> { select(:id, :title) }, class_name: 'Post'
end
```

Reference: [Rails Guides - Active Record Query Interface](https://guides.rubyonrails.org/active_record_querying.html#selecting-specific-fields)
