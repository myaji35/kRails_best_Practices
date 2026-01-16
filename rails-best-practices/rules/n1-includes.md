---
title: Use Includes to Prevent N+1 Queries
impact: CRITICAL
impactDescription: 100x-1000x faster, prevents database overload
tags: n+1, activerecord, performance, eager-loading
---

## Use Includes to Prevent N+1 Queries

Eager load associations with `includes` to prevent N+1 query problems. This is the most common performance issue in Rails applications.

**Why it matters:** N+1 queries happen when you load a collection and then access an association for each item, causing N additional queries. For 100 posts, this means 101 queries instead of 2.

**Incorrect (N+1 queries):**

```ruby
# Controller
@posts = Post.limit(10)

# View - This triggers 10 additional queries!
<% @posts.each do |post| %>
  <h2><%= post.title %></h2>
  <p>By <%= post.author.name %></p>  <!-- N+1 query here! -->
<% end %>

# SQL executed:
# SELECT * FROM posts LIMIT 10
# SELECT * FROM users WHERE id = 1
# SELECT * FROM users WHERE id = 2
# SELECT * FROM users WHERE id = 3
# ... (10 queries total for authors)
```

**Correct (eager loading with includes):**

```ruby
# Controller
@posts = Post.includes(:author).limit(10)

# View - No additional queries!
<% @posts.each do |post| %>
  <h2><%= post.title %></h2>
  <p>By <%= post.author.name %></p>  <!-- Already loaded! -->
<% end %>

# SQL executed (only 2 queries):
# SELECT * FROM posts LIMIT 10
# SELECT * FROM users WHERE id IN (1,2,3,4,5,6,7,8,9,10)
```

**Multiple associations:**

```ruby
# Incorrect - Multiple N+1 queries
@posts = Post.all
@posts.each do |post|
  post.author.name        # N+1
  post.comments.count     # N+1
  post.tags.map(&:name)   # N+1
end

# Correct - Eager load all associations
@posts = Post.includes(:author, :comments, :tags).all
@posts.each do |post|
  post.author.name
  post.comments.count
  post.tags.map(&:name)
end
```

**Nested associations:**

```ruby
# Load posts with authors and their companies
@posts = Post.includes(author: :company)

# Load posts with comments and comment authors
@posts = Post.includes(comments: :author)

# Complex nested loading
@posts = Post.includes(
  :author,
  :tags,
  comments: [:author, :likes]
)
```

**Performance Impact:**

```ruby
# Benchmark: Loading 100 posts with authors
# Without includes: 101 queries, 2.5s
Post.limit(100).map { |p| p.author.name }

# With includes: 2 queries, 0.15s (16x faster!)
Post.includes(:author).limit(100).map { |p| p.author.name }
```

**Detection with Bullet gem:**

```ruby
# Gemfile
gem 'bullet', group: :development

# config/environments/development.rb
config.after_initialize do
  Bullet.enable = true
  Bullet.alert = true
  Bullet.bullet_logger = true
  Bullet.console = true
  Bullet.rails_logger = true
end
```

**When to use includes vs preload vs eager_load:**

```ruby
# includes - Smart choice, uses preload or eager_load as needed
Post.includes(:author)

# preload - Separate queries, use when no WHERE on association
Post.preload(:author)

# eager_load - LEFT OUTER JOIN, use when filtering by association
Post.eager_load(:author).where(users: { active: true })
```

**Common patterns:**

```ruby
# API endpoint
def index
  @posts = Post
    .includes(:author, :tags, comments: :author)
    .page(params[:page])
  
  render json: @posts, include: [:author, :tags, :comments]
end

# Dashboard with counts
def dashboard
  @users = User
    .includes(:posts, :comments)
    .where(active: true)
  
  # No N+1 when accessing counts
  @users.each do |user|
    puts "#{user.name}: #{user.posts.size} posts, #{user.comments.size} comments"
  end
end
```

Reference: [Rails Guides - Eager Loading Associations](https://guides.rubyonrails.org/active_record_querying.html#eager-loading-associations)
