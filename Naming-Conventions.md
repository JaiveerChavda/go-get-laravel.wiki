# Here are some naming conventions for Laravel you should follow.

## Table of Contents
- [Naming Conventions for Laravel](#naming-conventions-for-laravel)
  - [Relationships](#relationships)
  - [Config and Language Files](#config-and-language-files)
  - [Controllers](#controllers)
  - [Contracts (Interfaces)](#contracts-interfaces)
  - [Enums](#enums)
  - [Database](#database)
  - [Requests and Forms](#requests-and-forms)
  - [Methods](#methods)
  - [Objects and Variables](#objects-and-variables)
  - [Routes](#routes)
  - [Views](#views)
- [Resource Table](#resource-table)

## Naming Conventions for Laravel

### Relationships
- All other relationships: plural, camelCase
> [!TIP] 
> Good Examples:
>  - articles, roles, permissions, articles, comments, photos, childComments

> [!WARNING] 
> Bad Examples:
>  - getArticles, article, child_comments, ChildComments

- hasOne or belongsTo relationship: singular, camelCase
> [!TIP] 
> Good Examples:
>  - article, comment, photo, childComment

> [!WARNING] 
> Bad Examples:
>  - getArticle, articles, child_comments, ChildComment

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
- Method: camelCase - get_all (Bad Example: getAll)
- Method in test class: camelCase - test_guest_cannot_see_article (Bad Example: testGuestCannotSeeArticle)

### Objects and Variables
- Object: descriptive, singular - $active_user = User::active()->first() (Bad Examples: $users, $obj)
- Variable: camelCase - $articles_with_author (Bad Example: $articlesWithAuthor)

### Routes
- Route: plural - articles/1 (Bad Example: article/1)
- Route name: snake_case with dot notation - users.show_active (Bad Examples: users.show-active, show-active-users)

### Views
- View: kebab-case - show-filtered.blade.php (Bad Examples: showFiltered.blade.php, show_filtered.blade.php)

### Tests
- Test class: singular, descriptive - ArticleControllerTest (Bad Example: ArticlesControllerTest)
- Test method: camelCase, descriptive - test_guest_cannot_see_article (Bad Example: testGuestCannotSeeArticle)

### Constants
- Constant: uppercase, snake_case - MAX_ATTEMPTS (Bad Example: maxAttempts)

### Helper Functions
- Function: camelCase - generateToken (Bad Example: generate_token)

### Middleware
- Middleware: singular, descriptive - AuthenticateUser (Bad Example: AuthenticateUsers)

### Traits
- Trait: adjective or noun - HasPermissions (Bad Examples: HasPermission, PermissionTrait)

### Exceptions
- Exception: singular, descriptive - InvalidCredentialsException (Bad Example: InvalidCredentialException)

### Events
- Event: past tense, descriptive - UserLoggedIn (Bad Example: UserLogin)

### Jobs
- Job: descriptive, present tense - SendEmail (Bad Example: EmailSender)

### Queues
- Queue: descriptive, present tense - ProcessPayment (Bad Example: PaymentProcessor)

### Policies
- Policy: singular, descriptive - ArticlePolicy (Bad Example: ArticlesPolicy)

### Factories
- Factory: singular, descriptive - UserFactory (Bad Example: UsersFactory)

### Seeders
- Seeder: plural, descriptive - UsersTableSeeder (Bad Example: UserTableSeeder)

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