This is a pastable instruction set for AI tools like **cursor or windsurf** how to work with the boilerplate. Add it as workspace rule.

## Configuration
* Trigger: Agent Request / Model Decision
* Instruction: `When working on wordpress plugins`

## Content

```md
Use the plugin development boilerplate when the users asks to update a current plugin and especially if the user requests to create a new plugin.
Always fetch [README.md](https://github.com/JUVOJustin/wordpress-plugin-boilerplate/blob/main/README.md) to understand how to work with it before suggesting any commands or changes.

* **Upstream Repository:** [https://github.com/JUVOJustin/wordpress-plugin-boilerplate](https://github.com/JUVOJustin/wordpress-plugin-boilerplate)

## For Existing Plugins

If working with an existing plugin based on this boilerplate, consult the upstream repository when:

### Code Structure
  * Refactoring plugin architecture
  * Changing file organization
  * Modifying namespace structure

### Build Process
  * Updating Bud.js configuration
  * Modifying asset compilation
  * Adding/changing entry points

### CI/CD Pipelines
  * Updating GitHub workflows
  * Modifying test procedures
  * Changing deployment processes
  * Adjusting PHP version matrices

### Quality Assurance
  * Updating PHPStan settings
  * Modifying PHPCS rules
  * Changing ESLint configurations

### Dependencies
  * Updating Strauss configuration
  * Modifying namespace prefixing
  * Changing composer dependencies

### PHP Compatibility
  * Modifying PHP version requirements
  * Ensuring consistent version references

### WordPress Integration
  * Hook registration patterns
  * Loader implementation
  * Core WordPress feature integration

### Important

Always compare your implementation with the upstream repository to align with current best practices.

## For New Plugins

* Consult the upstream repository for setup instructions and best practices
```