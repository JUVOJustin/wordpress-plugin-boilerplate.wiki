# General Coding & Language Guidelines
This is a pastable instruction set for AI tools like **cursor or windsurf** how to work with wordpress code. Add it as workspace rule.

## Configuration
* Trigger: Always
* Instruction: `When working on wordpress code like plugins or themes`

## Content
The rules can be found here: [base.md](https://raw.githubusercontent.com/JUVOJustin/wordpress-llm-rules/main/base.md)

# WP Query Guidelines
This is a pastable instruction set for AI tools like **cursor or windsurf** how to work with the boilerplate. Add it as workspace rule.

## Configuration
* Trigger: Agent Request / Model Decision
* Instruction: `When building WP_Queries`

## Content
The rules can be found here: [queries.md](https://raw.githubusercontent.com/JUVOJustin/wordpress-llm-rules/main/queries.md)

# Prompt / Workflow Examples
## Update README.md file
```md
You are tasked with updating or creating the README.md file for the WordPress plugin. To accomplish this task, follow these instructions carefully:

1. First, review the content of the upstream README.md file:
<upstream_readme>
[README.md](https://raw.githubusercontent.com/JUVOJustin/wordpress-plugin-boilerplate/main/README.md)
</upstream_readme>

2. Next, examine the current content of the local README.md file (if it exists):
<local_readme>
{{LOCAL_README}}
</local_readme>

3. Then, analyze the plugin files:
<plugin_files>
{{PLUGIN_FILES}}
</plugin_files>

4. Analyze the upstream README:
   - Identify information specific to the initial setup or boilerplate.
   - Note any best-practice implementations mentioned.
   - Identify generally applicable information such as structure, commands, and coding rules.

5. Analyze the local README:
   - Identify any existing plugin-specific information.
   - Note any outdated or irrelevant information.

6. Analyze the plugin files:
   - Determine the scope of the plugin.
   - Identify specific functionalities built into the plugin.
   - Look for integrations with other plugins.
   - Identify any REST API endpoints.
   - Look for new CLI commands.
   - Identify any shortcodes.
   - Note any registered Post Types and Taxonomies, and check if they have a model representation in PHP.

7. Update the local README:
   - Remove any setup instructions specific to the boilerplate.
   - Include generally applicable information from the upstream README (structure, commands, coding rules, etc.).
   - Add or update information about:
     a. The scope of the plugin
     b. Specific functionalities
     c. Plugin integrations
     d. REST API endpoints
     e. New CLI commands
     f. Shortcodes
     g. Registered Post Types, Taxonomies, and their model representations

8. Format your final output:
   - Present the updated README content.
   - Ensure the content is well-structured and easy to read.

Your final output should only include the updated README content. Do not include any of your analysis or thought process in the final output.
```

## Install PHPCS/PHPCBF/PHPSTAN with boilerplate config
```md
# Goal
Bring this repository (currently on an older snapshot of the boiler‑plate) in line with the latest upstream coding‑standard and CI configuration.

# Authoritative sources
Download these files verbatim and treat them as canonical:
- phpcs.xml
- phpstan.neon
- composer.json
- .github/workflows/test-analyse.yml
(Direct raw URLs)
https://raw.githubusercontent.com/JUVOJustin/wordpress-plugin-boilerplate/refs/heads/main/phpcs.xml
https://raw.githubusercontent.com/JUVOJustin/wordpress-plugin-boilerplate/refs/heads/main/phpstan.neon
https://raw.githubusercontent.com/JUVOJustin/wordpress-plugin-boilerplate/refs/heads/main/composer.json
https://raw.githubusercontent.com/JUVOJustin/wordpress-plugin-boilerplate/refs/heads/main/.github/workflows/test-analyse.yml

# Tasks
1. **Synchronise configuration**
   • Replace or merge the local counterparts with the downloaded versions, preserving unique local settings but preferring upstream on conflicts.
2. **Composer**
   • Ensure `require-dev` lists all tools referenced by the new configs (phpcs/phpcbf, phpstan, custom sniffs, etc.).
   • Copy every relevant `scripts` entry from the upstream `composer.json` so that shortcuts like `composer phpcs`, `composer phpcbf`, and `composer phpstan` work identically in this repository.
   • Where a package already exists, upgrade it to the version required upstream.
3. **GitHub Actions**
   • In `test-analyse.yml`, add a step that runs `composer phpcs -- --standard=phpcs.xml` and fails on coding‑standard **errors**.
   • Leave the existing matrix/cache/setup logic untouched.
4. **Validation**
   • From a clean checkout, the commands below must exit 0:
     ```bash
     composer install
     composer phpcs
     composer phpstan
     ```
5. **Execute quality tools**
   • After setup, run each Composer script copied in step 2 to confirm they behave as expected:
     ```bash
     composer phpcs
     composer phpcbf
     composer phpstan
     ```
   • Ensure these scripts are also executed within the CI workflow (where appropriate) and finish without errors.                                                                                                              
```

## Run quality tools
```md
Run phpcs and phpstan defined in the plugins composer.json.
* DO NOT run any unconfigured tool
* ALWAYS run commands defined in composer.json to run the tools. DO NOT use the binaries directly
* If phpcs reports issues first run phpcbf to apply autofixing
* ALWAYS fix Errors
* DO NOT automatically fix warnings. After fixing the errors ask the user if warnings should be fixed too
```