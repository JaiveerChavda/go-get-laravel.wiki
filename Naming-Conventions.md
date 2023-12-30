# Here are some naming conventions for Laravel you should follow.

## Naming Conventions for Laravel
- All other relationships: plural - articleComments (Bad Examples: articleComment, article_comments)
    - Explanation: Use the plural form for relationship names to indicate that there can be multiple related items. For example, if an article can have multiple comments, the relationship name should be `articleComments`.

- Config: snake_case - google_calendar.php (Bad Examples: googleCalendar.php, google-calendar.php)
    - Explanation: Use snake_case for config file names to ensure consistency and readability. For example, a config file for Google Calendar should be named `google_calendar.php`.

- Config and language files index: snake_case - articles_enabled (Bad Examples: ArticlesEnabled; articles-enabled)
    - Explanation: Use snake_case for index names in config and language files. For example, if you have an index for enabling articles, it should be named `articles_enabled`.

- Controller: singular - ArticleController (Bad Example: ArticlesController)
    - Explanation: Use the singular form for controller names to indicate that each controller handles a single resource. For example, a controller for articles should be named `ArticleController`.

- Contract (interface): adjective or noun - AuthenticationInterface (Bad Examples: Authenticatable, IAuthentication)
    - Explanation: Use an adjective or noun for contract names to indicate the purpose or role of the contract. For example, an authentication contract can be named `AuthenticationInterface`.

- Enum: singular - UserType (Bad Examples: UserTypes, UserTypeEnum)
    - Explanation: Use the singular form for enum names to indicate that each enum represents a single type. For example, a user type enum should be named `UserType`.

- Foreign key: singular model name with _id suffix - article_id (Bad Examples: ArticleId, id_article, articles_id)
    - Explanation: Use the singular form of the model name with the `_id` suffix for foreign key names. For example, if an article has a foreign key to another table, it should be named `article_id`.

- FormRequest: singular - UpdateUserRequest (Bad Examples: UpdateUserFormRequest, UserFormRequest, UserRequest)
    - Explanation: Use the singular form for FormRequest names to indicate that each request handles a single resource. For example, a FormRequest for updating a user should be named `UpdateUserRequest`.

- hasOne or belongsTo relationship: singular - articleComment (Bad Examples: articleComments, article_comment)
    - Explanation: Use the singular form for relationship names to indicate that each item has a single related item. For example, if an article has a comment, the relationship name should be `articleComment`.

- Method: camelCase - getAll (Bad Example: get_all)
    - Explanation: Use camelCase for method names to improve readability and follow standard naming conventions. For example, a method for retrieving all items can be named `getAll`.

- Method in resource controller: [table](#Resource-table) - store (Bad Example: saveArticle)
    - Explanation: Use the appropriate [table](#Resource-table) name for methods in resource controllers to indicate the action being performed. For example, a method for storing an article can be named `store`.

- Method in test class: camelCase - testGuestCannotSeeArticle (Bad Example: test_guest_cannot_see_article)
    - Explanation: Use camelCase for method names in test classes to improve readability and follow standard naming conventions. For example, a test method for checking if a guest cannot see an article can be named `testGuestCannotSeeArticle`.

- Migration: 2017_01_01_000000_create_articles_table (Bad Example: 2017_01_01_000000_articles)
    - Explanation: Use the format `YYYY_MM_DD_HHMMSS_create_table_name` for migration names to ensure consistency and readability. For example, a migration for creating an articles table can be named `2017_01_01_000000_create_articles_table`.

- Model: singular - User (Bad Example: Users)
    - Explanation: Use the singular form for model names to indicate that each model represents a single item. For example, a model for a user should be named `User`.

- Model property: snake_case - $model->created_at (Bad Example: $model->createdAt)
    - Explanation: Use snake_case for model property names to ensure consistency and readability. For example, accessing the `created_at` property of a model should be done as `$model->created_at`.

- Object: descriptive, singular - $activeUser = User::active()->first() (Bad Examples: $users, $obj)
    - Explanation: Use descriptive singular names for objects to improve readability and indicate their purpose. For example, a variable representing an active user can be named `$activeUser`.

- Pivot table: singular model names in alphabetical order - article_user (Bad Examples: user_article, articles_users)
    - Explanation: Use the singular form of model names in alphabetical order for pivot table names to ensure consistency and readability. For example, if you have a pivot table for articles and users, it should be named `article_user`.

- Primary key: id (Bad Example: custom_id)
    - Explanation: Use `id` as the primary key name to follow standard naming conventions. Avoid using custom names for primary keys.

- Route: plural - articles/1 (Bad Example: article/1)
    - Explanation: Use the plural form for route names to indicate that the route handles multiple items. For example, a route for retrieving an article can be named `articles/1`.

- Route name: snake_case with dot notation - users.show_active (Bad Examples: users.show-active, show-active-users)
    - Explanation: Use snake_case with dot notation for route names to ensure consistency and readability. For example, a route for showing active users can be named `users.show_active`.

- Seeder: singular - UserSeeder (Bad Example: UsersSeeder)
    - Explanation: Use the singular form for seeder names to indicate that each seeder handles a single resource. For example, a seeder for users can be named `UserSeeder`.

- Table: plural - article_comments (Bad Examples: article_comment, articleComments)
    - Explanation: Use the plural form for table names to indicate that the table contains multiple items. For example, a table for article comments can be named `article_comments`.

- Table column: snake_case without model name - meta_title (Bad Examples: MetaTitle; article_meta_title)
    - Explanation: Use snake_case without the model name for table column names to ensure consistency and readability. For example, a column for the meta title of an article should be named `meta_title`.

- Trait: adjective - Notifiable (Bad Example: NotificationTrait)
    - Explanation: Use an adjective form for trait names to indicate the trait's purpose or role. For example, a trait for making a class notifiable can be named `Notifiable`.

- Trait [(PSR)](https://www.php-fig.org/bylaws/psr-naming-conventions/): adjective - NotifiableTrait (Bad Example: Notification)
    - Explanation: Use an adjective form for trait names to follow the [PSR naming conventions](https://www.php-fig.org/bylaws/psr-naming-conventions/). For example, a trait for making a class notifiable can be named `NotifiableTrait`.

- Variable: camelCase - $articlesWithAuthor (Bad Example: $articles_with_author)
    - Explanation: Use camelCase for variable names to improve readability and follow standard naming conventions. For example, a variable representing articles with an author can be named `$articlesWithAuthor`.

- View: kebab-case - show-filtered.blade.php (Bad Examples: showFiltered.blade.php, show_filtered.blade.php)
    - Explanation: Use kebab-case for view file names to ensure consistency and readability. For example, a view file for showing filtered content can be named `show-filtered.blade.php`.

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