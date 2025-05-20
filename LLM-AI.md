# Rule instructions
This is a pastable instruction set for AI tools like **cursor or windsurf** how to work with the boilerplate. Add it as workspace rule.

## Configuration
* Trigger: Agent Request / Model Decision
* Instruction: `When working on wordpress plugins`

## Content

````md
# WordPress Development

## 1. Environment & Folder Structure

- **Development Context**: Plugins and themes are located within a full WordPress environment, typically under `wp-content/plugins` or `wp-content/themes`.

## 2. Plugin Boilerplate: Foundation & Best Practices

- **Boilerplate Requirement**:  
  Whenever asked to create or update a plugin—especially when requested to create a new one—**always use the official [wordpress-plugin-boilerplate](https://github.com/JUVOJustin/wordpress-plugin-boilerplate)** as your starting point. Use the github mcp to fetch the repo if possible.
- **Upstream Reference**:  
  Before making any code suggestions, commands, or structural changes, consult the [README.md](https://github.com/JUVOJustin/wordpress-plugin-boilerplate/blob/main/README.md) and compare your implementation with the latest upstream repository to ensure best practices and alignment.

---

## 3. General Coding & Language Guidelines

### 3.1 All Languages

- **Adhere to WordPress code styling**
- **Provide docblocks** for all functions, classes, and files
- **English only**: Always generate code and comments in English, regardless of input language
- **Early Return/Exit**: Use early return/exit patterns for condition checks to simplify nesting and enhance readability
- **Focus on readability & clean code principles**

---

### 3.2 PHP Specific Guidelines

- **Always** add the opening `<?php` tag at the top of each file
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
    - current_datetime() retrieves current moment of time as DateTimeImmutable object.
    - get_post_datetime() retrieves post time as DateTimeImmutable object.
    - get_post_timestamp() retrieves post time as Unix timestamp.
    - wp_date( string $format, int $timestamp = null, DateTimeZone $timezone = null ): string|false . Timestamp is the curent time by default. Timezone defaults to timezone from site settings.
---

### 3.3 JavaScript Guidelines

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


---

## 4. Boilerplate-Related Process & Upstream Sync

### 4.1 Existing Plugins Based on the Boilerplate
When working with an existing plugin built from the aforementioned boilerplate, always cross-reference the [upstream repository](https://github.com/JUVOJustin/wordpress-plugin-boilerplate) when modifying core structures:
The [README.md](https://github.com/JUVOJustin/wordpress-plugin-boilerplate/blob/main/README.md) contains additional instructions for each section of the process.

#### Code Structure
- Refactor plugin architecture, file organization, or namespace structure **only** in accord with upstream

#### Build Process
- Update Bud.js config, asset compilation, or entry points according to upstream practices

#### CI/CD Pipelines
- Amend GitHub workflows, testing, deployment, or PHP version matrices in line with the boilerplate patterns

#### Quality Assurance
- Modify PHPStan, PHPCS, or ESLint configs to mirror upstream quality standards

#### Dependencies
- Update Strauss config, namespace prefixing, or composer dependencies respecting boilerplate recommendations

#### PHP Compatibility
- README.md contains infos how to update the php version
- Any changes to required PHP version or references must be consistent across the codebase and should reflect upstream’s standards

#### WordPress Integration
- Follow patterns set forth by the boilerplate for hook registration, loader implementation, and core integration as described in the README.md

**Always cross-check changes with the upstream repository to remain current with industry and repository best practices.**

---

### 4.2 New Plugins

- **Consult the boilerplate repository** for setup, structure, and recommended practices before writing or suggesting code
---

## 5 Debugging & Quality Assurance

### Static code analysis (PHPStan)
#### Third party classes
Third-party class errors: When PHPStan reports "Class not found" or "unknown class" errors for third-party plugins or themes, add specific ignore patterns to the ignoreErrors section in phpstan.neon:
ignoreErrors:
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

# Prompt / Workflow Examples
## Run quality tools
```md
Run phpcbf and phpstan from the plugins composer.json. Fix upcomming issues. If phpcbf reports remaining errors fix them too. Aftwerwards ask again if open warnings should also be fixed.
```