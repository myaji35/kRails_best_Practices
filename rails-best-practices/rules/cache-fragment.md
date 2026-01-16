---
title: Use Fragment Caching for Expensive Views
impact: HIGH
impactDescription: 10x-100x faster page rendering
tags: caching, views, performance, rails-cache
---

## Use Fragment Caching for Expensive Views

Cache expensive view fragments to avoid re-rendering the same content repeatedly. Fragment caching is one of the most effective ways to speed up Rails views.

**Why it matters:** Rendering complex partials with database queries, calculations, or formatting can be slow. Fragment caching stores the rendered HTML and serves it directly on subsequent requests.

**Incorrect (no caching):**

```erb
<!-- app/views/posts/show.html.erb -->
<div class="post">
  <h1><%= @post.title %></h1>
  
  <!-- This renders on every request, even if post hasn't changed -->
  <%= render 'post_stats', post: @post %>
  
  <!-- Expensive sidebar with multiple queries -->
  <aside>
    <%= render 'related_posts', post: @post %>
    <%= render 'popular_tags' %>
    <%= render 'recent_comments' %>
  </aside>
</div>
```

**Correct (with fragment caching):**

```erb
<!-- app/views/posts/show.html.erb -->
<div class="post">
  <h1><%= @post.title %></h1>
  
  <% cache @post do %>
    <%= render 'post_stats', post: @post %>
  <% end %>
  
  <aside>
    <% cache ['related_posts', @post] do %>
      <%= render 'related_posts', post: @post %>
    <% end %>
    
    <% cache 'popular_tags', expires_in: 1.hour do %>
      <%= render 'popular_tags' %>
    <% end %>
    
    <% cache 'recent_comments', expires_in: 5.minutes do %>
      <%= render 'recent_comments' %>
    <% end %>
  </aside>
</div>
```

**Russian Doll Caching (nested caching):**

```erb
<!-- Outer cache depends on post and its associations -->
<% cache [@post, @post.comments.maximum(:updated_at)] do %>
  <article>
    <h1><%= @post.title %></h1>
    <div><%= @post.content %></div>
    
    <section class="comments">
      <% @post.comments.each do |comment| %>
        <!-- Inner cache for each comment -->
        <% cache comment do %>
          <div class="comment">
            <strong><%= comment.author.name %></strong>
            <p><%= comment.body %></p>
          </div>
        <% end %>
      <% end %>
    </section>
  </article>
<% end %>
```

**Model setup for automatic cache expiration:**

```ruby
# app/models/post.rb
class Post < ApplicationRecord
  belongs_to :author
  has_many :comments
  
  # Touch author when post changes (expires author cache)
  belongs_to :author, touch: true
  
  # Update post's updated_at when comment changes
  has_many :comments, dependent: :destroy, touch: true
end

# app/models/comment.rb
class Comment < ApplicationRecord
  belongs_to :post, touch: true  # Expires post cache
  belongs_to :author, touch: true
end
```

**Collection caching:**

```erb
<!-- Cache each item in collection -->
<% cache_collection @posts, expires_in: 1.hour do |post| %>
  <%= render post %>
<% end %>

<!-- Equivalent to: -->
<% @posts.each do |post| %>
  <% cache post, expires_in: 1.hour do %>
    <%= render post %>
  <% end %>
<% end %>
```

**Cache keys with versioning:**

```ruby
# Good cache key patterns
cache @post                          # uses post.cache_key_with_version
cache [@post, current_user]          # user-specific cache
cache ['sidebar', @category, 'v2']   # manual versioning
cache @post, expires_in: 1.hour      # time-based expiration

# Cache key examples:
# posts/123-20240117001234567890
# posts/123-20240117001234567890/users/456-20240117001234567890
# sidebar/categories/789-20240117001234567890/v2
```

**Performance Impact:**

```ruby
# Benchmark: Rendering complex post page
# Without caching: 450ms per request
# With fragment caching: 15ms per request (30x faster!)

# First request (cache miss): 450ms
# Subsequent requests (cache hit): 15ms
```

**Cache configuration:**

```ruby
# config/environments/production.rb
config.cache_store = :redis_cache_store, {
  url: ENV['REDIS_URL'],
  expires_in: 90.minutes,
  namespace: 'myapp_cache'
}

# config/environments/development.rb
config.action_controller.perform_caching = true
config.cache_store = :memory_store
```

**Manual cache management:**

```ruby
# Read from cache
Rails.cache.read('expensive_calculation')

# Write to cache
Rails.cache.write('expensive_calculation', result, expires_in: 1.hour)

# Fetch (read or write if missing)
result = Rails.cache.fetch('expensive_calculation', expires_in: 1.hour) do
  # This block only runs on cache miss
  perform_expensive_calculation
end

# Delete from cache
Rails.cache.delete('expensive_calculation')

# Clear all cache
Rails.cache.clear
```

**Common patterns:**

```erb
<!-- User-specific caching -->
<% cache ['user_dashboard', current_user] do %>
  <%= render 'dashboard', user: current_user %>
<% end %>

<!-- Conditional caching -->
<% cache_if @post.published?, @post do %>
  <%= render @post %>
<% end %>

<!-- Cache with multiple dependencies -->
<% cache [@post, @post.comments.maximum(:updated_at), current_user.admin?] do %>
  <%= render 'admin_post_view', post: @post %>
<% end %>
```

Reference: [Rails Guides - Caching with Rails](https://guides.rubyonrails.org/caching_with_rails.html#fragment-caching)
