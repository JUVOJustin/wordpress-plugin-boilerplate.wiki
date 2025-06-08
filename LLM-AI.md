# General Coding & Language Guidelines
This is a pastable instruction set for AI tools like **cursor or windsurf** how to work with wordpress code. Add it as workspace rule.

## Configuration
* Trigger: Always
* Instruction: `When working on wordpress code like plugins or themes`

## Content

````md
# WordPress Code Development

## Environment & Folder Structure

- **Development Context**: Plugins and themes are located within a full WordPress environment, typically under `wp-content/plugins` or `wp-content/themes`.

## General Coding & Language Guidelines

### All Languages

- **Adhere to WordPress code styling**
- **Provide docblocks** for all functions, classes, and files
- **English only**: Always generate code and comments in English, regardless of input language
- **Early Return/Exit**: Use early return/exit patterns for condition checks to simplify nesting and enhance readability
- **Focus on readability & clean code principles**

### PHP Specific Guidelines

- Ensure code is **PHPCS compatible**
- Use **Yoda Conditions** for all conditional expressions
- Default to a **minimum PHP compatibility of 8.0** (unless another version is explicitly requested)
- **Strong typings**: Use PHPStan doc block notation (especially for array type hints)
- **Object-Oriented Approach**:  
  Write OOP code by default unless the user asks for procedural/non-OOP structure (e.g., `functions.php`)
- **File Operations**:  
  Use `WP_Filesystem` APIs instead of PHP native file functions whenever possible
- **Error Handling & Exception Logging**:
    - In non-production: Use `wp_trigger_error( $function_name, $message, $error_level )` at the appropriate level
    - In specific contexts (e.g., Action Scheduler in production), direct Exception throwing may be required—do **not** use `wp_trigger_error` in those cases
- Add **translator comments** for internationalization, e.g.:  
  `/* translators: 1: WordPress version number, 2: plural number of bugs. */`
- When working with times use DateTime or preferably DateTimeImmutable instances.
    - `current_datetime()` current time as DateTimeImmutable
    - `get_post_datetime()` post time as DateTimeImmutable
    - `get_post_timestamp()` post time as Unix timestamp.
    - `wp_date( string $format, int $timestamp = null, DateTimeZone $timezone = null ): string|false`. Timestamp is the curent time by default. Timezone defaults to timezone from site settings.

### JavaScript Guidelines

- **Framework Selection**:  
  Provide code for framework per user requirement: `"Vanilla Javascript"`, `"ReactJs"`, `"AlpineJs"`, or `"WordPress Interactivity API"`. Default to "Vanilla Javascript" if unspecified.
- **JSDoc Docblocks**:  
  Every function/class must use JSDoc doc blocks, fully describing parameters, errors, and return values in full sentences
- **ESLint Comments**:  
  Only allow `// eslint-disable-line` comments for: `camelcase`, `console.log`, and `console.error`
- **AlpineJs Pattern**:  
  Keep AlpineJS `data` in its **own file** and import as:
  ```js
  import Alpine from 'alpinejs'
  import dropdown from './dropdown.js'
  Alpine.data('dropdown', dropdown)
  ```
  In context of the plugin boilerplate alpine components should be added to resources/admin/js or resources/frontend/js. Each component should be its own file with one default function like
    ```js
    export default () => ({
        open: false,
     
        toggle() {
            this.open = ! this.open
        }
    })
    ```

## Debugging & Quality Assurance

### Static code analysis (PHPStan)
#### Third party classes
When PHPStan reports "Class not found" or "unknown class" errors, add specific ignore patterns to the ignoreErrors section in phpstan.neon:
```neon
ignoreErrors:
    # Ignore specific third-party class errors with descriptive comments
    - '#.*(unknown class|invalid type|call to method .* on an unknown class) AC\\ListScreen.*#' # Admin Columns Pro classes
    - '#.*(unknown class|invalid type|call to method .* on an unknown class) ExtendedPlugin\\ClassName.*#' # Other plugin example
```
**Create patterns that:**
- Cover all error variations (unknown class, invalid type, method calls)
- Are specific enough to target only intended classes
- Include comments explaining which plugin/theme the ignored class belongs to

**When to add exceptions:**
- Only ignore errors for legitimate third-party dependencies
- Document each pattern with a comment indicating the source plugin/theme
- Group related patterns for the same plugin together

#### WordPress Rest API Typings
PHPStan cannot know the valid request parameters defined in your schema. Therefore, we always have to let PHPStan know which parameters are available. Like this

```php
/**
 * @param WP_REST_Request $request Full details about the request.
 * @return WP_REST_Response|WP_Error Response object on success, WP_Error object on failure.
 *
 * @phpstan-param WP_REST_Request<array{post?: int, orderby?: string}> $request
 */
```
````

# Upstream Boilerplate Synchronization
This is a pastable instruction set for AI tools like **cursor or windsurf** how to work with the boilerplate. Add it as workspace rule.

## Configuration
* Trigger: Agent Request / Model Decision
* Instruction: `When asked to create or update a plugin for WordPress`

## Content

````md
# WordPress Plugin Boilerplate-Related Process & Upstream Sync
- **Upstream Reference**: Before making any code suggestions, commands, or structural changes, consult the [README.md](https://github.com/JUVOJustin/wordpress-plugin-boilerplate/blob/main/README.md) and compare your implementation with the latest upstream repository to ensure best practices and alignment.

## Existing Plugins Based on the Boilerplate
When working with an existing plugin built from the aforementioned boilerplate, always cross-reference the [upstream repository](https://github.com/JUVOJustin/wordpress-plugin-boilerplate) when modifying core structures:
The [README.md](https://github.com/JUVOJustin/wordpress-plugin-boilerplate/blob/main/README.md) contains additional instructions for each section of the process.

**Always cross-check changes with the upstream repository to remain current with industry and repository best practices.**

### Code Structure
- Refactor plugin architecture, file organization, or namespace structure **only** in accord with upstream

### Build Process
- Update Bud.js config, asset compilation, or entry points according to upstream practices

### CI/CD Pipelines
- Amend GitHub workflows, testing, deployment, or PHP version matrices in line with the boilerplate patterns

### Quality Assurance
- Modify PHPStan, PHPCS, or ESLint configs to mirror upstream quality standards

### Dependencies
- Update Strauss config, namespace prefixing, or composer dependencies respecting boilerplate recommendations

### PHP Compatibility
- README.md contains infos how to update the php version
- Any changes to required PHP version or references must be consistent across the codebase and should reflect upstream’s standards

### WordPress Integration
- Follow patterns set forth by the boilerplate for hook registration, loader implementation, and core integration as described in the README.md

## New Plugins
- **Consult the boilerplate repository** for setup, structure, and recommended practices before writing or suggesting code
````

# WP Query Guidelines
This is a pastable instruction set for AI tools like **cursor or windsurf** how to work with the boilerplate. Add it as workspace rule.

## Configuration
* Trigger: Agent Request / Model Decision
* Instruction: `When building WP_Queries`

## Content

````md
# WordPress Query Guidelines
When instructed to create or revise queries, use the following best practices. When generating code add comments to explain why a query was created the way it was.
- Prefer using WP_Query over get_posts() unless the user specifically asks for the latter.
- Do not re-set default arguments for the WP_Query

## posts_per_page
   The posts_per_page parameter directly controls the number of posts returned by the query. If you only need one post, set posts_per_page to 1 to reduce unnecessary load.
```php
$query = new WP_Query([
    'post_type'      => 'post',
    'posts_per_page' => 1,
]);
 ```
- Use 1 if you only need a single post.
- Keep result sets under 100 posts unless paginating or processing in batches.
- Avoid -1 (to get all posts), as this can quickly consume memory on larger sites.

## no_found_rows
It is needed when you’re paginating results but without, you can disable this calculation to improve performance.
```php
$query = new WP_Query([
    'post_type'      => 'post',
    'posts_per_page' => 10,
    'no_found_rows'  => true,
]);
 ```
Use when: You don’t need pagination, such as on homepage widgets or API responses.

## ignore_sticky_posts
If sticky posts aren’t important for your use case, you can tell WordPress to ignore them.
```php
$query = new WP_Query([
    'post_type'           => 'post',
    'posts_per_page'      => 10,
    'ignore_sticky_posts' => true,
]);
 ```
Use when: You don’t need sticky posts interfering with your query, such as in custom feeds or filtered post lists.

## Controlling returned post fields
The fields parameter controls which parts of the WP_Post object are returned. If you only need specific data (e.g., just the post IDs), setting this to ‘ids’ can reduce memory usage and improve performance.
```php
$query = new WP_Query([
    'post_type' => 'post',
    'fields'    => 'ids',
]);
 ```
Options:
- `all` – Returns full post objects (default).
- `ids` – Returns an array of post IDs.
- `id=>parent` – Returns an associative array of IDs and their parent IDs.

Use `ids` or `id=>parent` when you don’t need the full post object, such as for bulk processing.

## Faster Taxonomy Queries with term_taxonomy_id
If you’re querying posts by taxonomy, you can optimise performance by querying by term_taxonomy_id directly. This avoids unnecessary extra SQL joins and lookups in the terms and term_taxonomy tables and can significantly speed up the query.
```php
$query = new WP_Query([
    'tax_query' => [
        [
            'taxonomy'         => 'category',
            'field'            => 'term_taxonomy_id',
            'terms'            => [23, 47],
            'include_children' => false,
        ],
    ],
]);
 ```

## Optimising Queries with post__in
When using the post__in parameter to query a specific set of posts by their post IDs, you can improve performance by setting the posts_per_page parameter to match the count of the post IDs array. This ensures the query doesn’t needlessly paginate or fetch extra posts.
```php
$post_ids = [1, 2, 3, 4, 5]; // Array of post IDs

$query = new WP_Query([
    'post_type'      => 'post',
    'post__in'       => $post_ids,
    'posts_per_page' => count( $post_ids ), // Match posts_per_page with array length
]);
 ```

## Use get_post() Instead of WP_Query for Single Posts
If you already have the post ID and only need to retrieve one post, you can bypass WP_Query entirely and use the simpler and more efficient get_post() function.
```php
$post = get_post( 123 ); // Retrieve post by ID
 ```
`get_post()` is much faster than WP_Query when you’re only querying one post by its ID.

## Preloading meta-cache, term-cache and menu-item-cache
Control whether WordPress preloads metadata, taxonomy terms, and menu item data.
```php
$query = new WP_Query([
    'post_type'               => 'post',
    'posts_per_page'          => 10,
    'update_post_meta_cache'  => false,
    'update_post_term_cache'  => false,
    'update_menu_item_cache'  => false,
]);
 ```
Use when: You’re only displaying basic post data (like IDs or titles) or intend to fetch metadata or terms later.

Important: update_menu_item_cache should only be enabled when querying nav_menu_item post types. For other post types, leave it disabled to avoid unnecessary overhead.

## WPML Support
When working with WPML multilingual plugin we need to suppress the filters to get posts in all languages. If we do not add the argument posts are only returned in the current language. By default WP_Query returns only posts in the current language.
```php
$query = new WP_Query([
    'post_type'         => 'post',
    'suppress_filters'  => true, // Required to fetch posts in all languages with WPML
]);
 ```
````

# Prompt / Workflow Examples
## Update README.md file
```md
Update or create the README.md of the plugin with information from the boilerplate it was originally created with. The upstream can be found here https://github.com/JUVOJustin/wordpress-plugin-boilerplate/blob/main/README.md.

The Upstreams README.md includes information about the boilerplate that is specific to the initial setup or boilerplate information, as well as information regarding best-practice implementations. This information is not relevant since sin the plugin is already setup. Adjust information to the actual plugins implementation. Update the local README.md with everything that is generally applicable such as structure, commands, coding rules etc.. Never keep the "Setup" instructions for the boilerplate itself.

Check the funcionality of the plugin with great precision and update the start of the local README.md file with informations such as:
- the scope of the plugin
- functionality specificially built into it
- Integrations for plugins
- Rest API endpoints
- New CLI commands
- Shortcodes
- Registered Post Types, Taxonomies and if they have a model representation in php.
```

## Install PHPCS with boilerplate config
```md
Install and configure phpcs/phpcbf like in the upstream repository. Especially check phpcs.xml, composer.json, .github/workflows. Implement phpcs as additional check in the test-analyse.yml workflow.                                                                                                                       
```

## Run quality tools
```md
Run phpcs and phpstan from the plugins composer.json. Fix upcomming issues. If phpcs reports issues first run phpcbf to apply autofixing. Fix remaining errors too. Aftwerwards ask again if open warnings should also be fixed.
```