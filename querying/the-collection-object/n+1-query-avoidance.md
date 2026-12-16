# Eager Loading

Eager loading helps avoid N+1 queries when reading associations for many records.

Without eager loading:

```crystal
Post.query.each do |post|
  puts post.user.email
end
```

This can run one query for posts, then one query per post for `user`.

With eager loading:

```crystal
Post.query.with_user.each do |post|
  puts post.user.email
end
```

Lustra loads the related users in an additional query and stores them in the collection's association cache.

## `with_*` Helpers

Association macros generate `with_*` helpers on collections:

```crystal
User.query.with_posts
Post.query.with_user
User.query.with_profile
Post.query.with_tags
```

The helper name follows the association name:

```crystal
class User
  include Lustra::Model

  has_many posts : Post
end

User.query.with_posts
```

## When Queries Run

Calling `with_posts` does not immediately execute SQL. It registers work that runs just before the parent query is fetched.

```crystal
query = User.query.with_posts # no SQL yet
users = query.to_a            # parent query and eager-loading query run here
```

The eager-loaded records are cached on the returned models. Later association calls use that cache:

```crystal
users.each do |user|
  user.posts.each do |post| # uses eager-loaded cache
    puts post.title
  end
end
```

The cache belongs to the collection/model instances involved in that fetch. It is not a global cache.

Executing the same eager-loaded query again creates a fresh association cache for that fetch:

```crystal
query = User.query.where(id: user.id).with_posts
before = query.to_a.first

post = Post.create!(user_id: user.id, title: "New post")
after = query.to_a.first

after.posts.map(&.id).includes?(post.id) # => true
```

Models returned by an earlier fetch keep their earlier association cache. In this example, `before.posts` does not include the new post. Fetch again when you need current association data.

Use `dup` for independent query branches. Eager-loading helpers attached to the base query are preserved, and each copy loads associations using its own filters and cache:

```crystal
base = User.query.where(active: true).with_posts
admins = base.dup.where(role: "admin")
editors = base.dup.where(role: "editor")
```

Adding eager-loading helpers to a copy does not modify the original query's hook list.

## Cost

Each `with_*` helper normally adds one extra query per association level.

```crystal
User.query.with_posts.to_a
# roughly:
# SELECT * FROM posts WHERE user_id IN (...)
# SELECT * FROM users
```

Nested eager loading adds more queries:

```crystal
User.query.with_posts(&.with_tags).to_a
# users query
# posts query
# tags query
```

Use eager loading when you will actually read the association for many parent records. Avoid it when only a few records need the association.

## Refining Eager-Loaded Associations

Pass a block to refine the association query:

```crystal
User.query.with_posts do |posts|
  posts.where(published: true).order_by(created_at: :desc)
end
```

You can nest eager loading:

```crystal
User.query.with_posts do |posts|
  posts.where(published: true).with_tags
end
```

The shorthand form is useful with scopes:

```crystal
User.query.with_posts(&.published.with_tags)
```

## Custom Fields

The generated `belongs_to` helper accepts `fetch_columns: true`:

```crystal
Post.query.with_user(fetch_columns: true) do |users|
  users.select("users.*", "LOWER(users.email) AS normalized_email")
end
```

Use this when you need custom selected fields from the eager-loaded parent.
Direct `has_many` and `has_one` helpers do not take this argument.

## Caveats

`with_*` uses the parent query as a subquery when loading related records. If the parent query is expensive, the eager-loading query can also be expensive.

For large or complex parent queries, inspect the generated SQL and PostgreSQL query plan.
