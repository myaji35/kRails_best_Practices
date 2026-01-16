# 🚀 Korean Rails Best Practices

> Ruby on Rails 성능 최적화 베스트 프랙티스를 한국어로 정리하고 AI 에이전트가 활용할 수 있도록 구성한 스킬 저장소

## 📚 개요

이 저장소는 **Ruby on Rails 성능 최적화 가이드라인**을 포함합니다.

- **40개의 성능 최적화 규칙**
- **8개 카테고리** (우선순위 기반)
- **AI 에이전트 자동 활용** 가능
- **한국어 가이드** 포함

## 🎯 주요 특징

### 1. 체계적인 우선순위 분류

| 우선순위 | 카테고리 | 규칙 수 | 영향도 |
|---------|---------|--------|--------|
| 🔴 CRITICAL | Database Query Optimization | 5 | 50-90% 성능 향상 |
| 🔴 CRITICAL | N+1 Query Prevention | 5 | 100x-1000x 빠름 |
| 🟠 HIGH | Caching Strategies | 5 | 10x-100x 빠름 |
| 🟠 HIGH | ActiveRecord Performance | 5 | 30-70% 성능 향상 |
| 🟡 MEDIUM | Controller Optimization | 5 | 20-40% 개선 |
| 🟡 MEDIUM | View Performance | 5 | 10x-50x 빠름 |
| 🟡 MEDIUM-HIGH | Background Jobs | 5 | 비동기 처리 |
| 🟠 HIGH | Security & Best Practices | 5 | 보안 강화 |

### 2. 실용적인 코드 예시

각 규칙마다 다음을 포함:
- ❌ **잘못된 예시** (문제점 설명)
- ✅ **올바른 예시** (해결 방법)
- 📊 **성능 개선 효과**
- 🔗 **참고 자료**

### 3. AI 에이전트 자동 활용

AI 에이전트가 Rails 코드 작성/리뷰 시 자동으로 베스트 프랙티스를 적용합니다.

## 📁 디렉토리 구조

```
kRails_best_Practices/
├── README.md                          # 이 파일
├── AI_AGENT_SKILLS_GUIDE.md          # AI 에이전트 사용 가이드 (한국어)
├── rails-best-practices/              # Rails 베스트 프랙티스 스킬
│   ├── SKILL.md                       # 스킬 메타데이터 및 빠른 참조
│   ├── AGENTS.md                      # 전체 규칙 상세 문서
│   └── rules/                         # 40개 개별 규칙 파일
│       ├── db-select-specific.md      # DB 쿼리 최적화
│       ├── n1-includes.md             # N+1 쿼리 방지
│       ├── cache-fragment.md          # 프래그먼트 캐싱
│       └── ... (37개 더)
```

## 🚀 빠른 시작

### 1. 저장소 클론

```bash
git clone https://github.com/myaji35/kRails_best_Practices.git
cd kRails_best_Practices
```

### 2. 프로젝트에 설치

```bash
# 프로젝트 루트에 .agent/skills 디렉토리 생성
mkdir -p your-rails-project/.agent/skills

# 스킬 복사
cp -r rails-best-practices your-rails-project/.agent/skills/
```

### 3. AI 에이전트 활용

AI 에이전트가 자동으로 스킬을 인식하고 활용합니다.

## 📖 사용 방법

### 빠른 참조

```bash
# 전체 규칙 목록 확인
cat rails-best-practices/SKILL.md

# 특정 규칙 확인
cat rails-best-practices/rules/n1-includes.md
cat rails-best-practices/rules/cache-fragment.md
```

## 💡 핵심 규칙 미리보기

### 🔴 CRITICAL: N+1 쿼리 방지

```ruby
# ❌ 나쁨: N+1 쿼리 (101개 쿼리)
@posts = Post.limit(100)
@posts.each do |post|
  puts post.author.name  # 100번의 추가 쿼리!
end

# ✅ 좋음: Eager loading (2개 쿼리)
@posts = Post.includes(:author).limit(100)
@posts.each do |post|
  puts post.author.name  # 이미 로드됨!
end
```

**효과**: 100x-1000x 빠름, 데이터베이스 부하 감소

### 🔴 CRITICAL: 필요한 컬럼만 선택

```ruby
# ❌ 나쁨: 모든 컬럼 로드 (450MB 메모리)
users = User.all
users.map(&:email)

# ✅ 좋음: 필요한 컬럼만 (45MB 메모리, 10x 적음)
users = User.select(:id, :email)
users.map(&:email)

# ✅ 더 좋음: pluck 사용 (30MB 메모리, 15x 적음)
emails = User.pluck(:email)
```

**효과**: 메모리 50-90% 감소, 쿼리 3x 빠름

### 🟠 HIGH: 프래그먼트 캐싱

```erb
<!-- ❌ 나쁨: 매 요청마다 렌더링 (450ms) -->
<%= render 'expensive_sidebar' %>

<!-- ✅ 좋음: 캐싱 사용 (15ms, 30x 빠름) -->
<% cache 'sidebar', expires_in: 1.hour do %>
  <%= render 'expensive_sidebar' %>
<% end %>
```

**효과**: 페이지 렌더링 10x-100x 빠름

### 🟠 HIGH: Counter Cache 사용

```ruby
# ❌ 나쁨: 매번 COUNT 쿼리
class Post < ApplicationRecord
  has_many :comments
end

@post.comments.count  # SELECT COUNT(*) FROM comments WHERE post_id = ?

# ✅ 좋음: Counter cache 사용
class Post < ApplicationRecord
  has_many :comments
end

class Comment < ApplicationRecord
  belongs_to :post, counter_cache: true
end

# Migration
add_column :posts, :comments_count, :integer, default: 0

@post.comments_count  # 쿼리 없음, 컬럼에서 바로 읽음!
```

**효과**: COUNT 쿼리 제거, 즉시 응답

## 📊 예상 성능 향상

| 영역 | 개선율 |
|------|--------|
| N+1 쿼리 제거 | **100x-1000x 빠름** |
| 메모리 사용 | **50-90% 감소** |
| 페이지 렌더링 | **10x-100x 빠름** |
| 데이터베이스 부하 | **70-90% 감소** |
| API 응답 시간 | **50-80% 개선** |

## 🎓 학습 자료

### 공식 문서
- [Rails Guides - Active Record Query Interface](https://guides.rubyonrails.org/active_record_querying.html)
- [Rails Guides - Caching with Rails](https://guides.rubyonrails.org/caching_with_rails.html)
- [Rails Guides - Active Record Associations](https://guides.rubyonrails.org/association_basics.html)

### 추천 Gem
- [Bullet](https://github.com/flyerhzm/bullet) - N+1 쿼리 감지
- [Rack Mini Profiler](https://github.com/MiniProfiler/rack-mini-profiler) - 성능 프로파일링
- [Skylight](https://www.skylight.io/) - APM 모니터링

## 🛠️ 개발 도구

### Bullet Gem 설정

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

### 성능 측정

```ruby
# Benchmark 예시
require 'benchmark'

time = Benchmark.measure do
  # 측정할 코드
  Post.includes(:author).limit(100).each do |post|
    post.author.name
  end
end

puts "실행 시간: #{time.real}초"
```

## 🔄 업데이트

최신 버전으로 업데이트하려면:

```bash
cd kRails_best_Practices
git pull origin main
```

## 📝 라이선스

MIT License

## 🤝 기여

개선 사항이나 한국어 번역 기여는 언제나 환영합니다!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📧 문의

- **GitHub**: [@myaji35](https://github.com/myaji35)
- **Repository**: [kRails_best_Practices](https://github.com/myaji35/kRails_best_Practices)

---

**마지막 업데이트**: 2026-01-17  
**버전**: 1.0.0  
**언어**: 한국어 (Korean) + English
