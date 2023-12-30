# Here are some naming conventions for Laravel you should follow.

## Naming Conventions for Laravel

### Relationships
- All other relationships: plural - articleComments (Bad Examples: articleComment, article_comments)
- hasOne or belongsTo relationship: singular - articleComment (Bad Examples: articleComments, article_comment)

### Config and Language Files
- Config: snake_case - google_calendar.php (Bad Examples: googleCalendar.php, google-calendar.php)
- Config and language files index: snake_case - articles_enabled (Bad Examples: ArticlesEnabled; articles-enabled)

### Controllers
- Controller: singular - ArticleController (Bad Example: ArticlesController)

### Contracts (Interfaces)
- Contract (interface): adjective or noun - AuthenticationInterface (Bad Examples: Authenticatable, IAuthentication)

### Enums
- Enum: singular - UserType (Bad Examples: UserTypes, UserTypeEnum)

### Database
- Foreign key: singular model name with _id suffix - article_id (Bad Examples: ArticleId, id_article, articles_id)
- Migration: 2017_01_01_000000_create_articles_table (Bad Example: 2017_01_01_000000_articles)
- Model: singular - User (Bad Example: Users)
- Pivot table: singular model names in alphabetical order - article_user (Bad Examples: user_article, articles_users)
- Primary key: id (Bad Example: custom_id)
- Table: plural - article_comments (Bad Examples: article_comment, articleComments)
- Table column: snake_case without model name - meta_title (Bad Examples: MetaTitle; article_meta_title)

### Requests and Forms
- FormRequest: singular - UpdateUserRequest (Bad Examples: UpdateUserFormRequest, UserFormRequest, UserRequest)
- Method in resource controller: [table](#Resource-table) - store (Bad Example: saveArticle)

### Methods
- Method: camelCase - getAll (Bad Example: get_all)
- Method in test class: camelCase - testGuestCannotSeeArticle (Bad Example: test_guest_cannot_see_article)

### Objects and Variables
- Object: descriptive, singular - $activeUser = User::active()->first() (Bad Examples: $users, $obj)
- Variable: camelCase - $articlesWithAuthor (Bad Example: $articles_with_author)

### Routes
- Route: plural - articles/1 (Bad Example: article/1)
- Route name: snake_case with dot notation - users.show_active (Bad Examples: users.show-active, show-active-users)

### Views
- View: kebab-case - show-filtered.blade.php (Bad Examples: showFiltered.blade.php, show_filtered.blade.php)

## Resource Table
| Verb      | URI                        | Action  | Route Name          |
|-----------|----------------------------|---------|---------------------|
| GET       | /photos                    | index   | photos.index        |
| GET       | /photos/create             | create  | photos.create       |
| POST      | /photos                    | store   | photos.store        |
| GET       | /photos/{photo}            | show    | photos.show         |
| GET       | /photos/{photo}/edit       | edit    | photos.edit         |
| PUT/PATCH | /photos/{photo}            | update  | photos.update       |
| DELETE    | /photos/{photo}            | destroy | photos.destroy      |