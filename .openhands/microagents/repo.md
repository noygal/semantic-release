

# semantic-release Project Overview

## Description
**semantic-release** is a tool that automates the entire package release workflow, including determining the next version number, generating release notes, and publishing the package. It follows the [Semantic Versioning](http://semver.org) specification and uses commit messages to determine the impact of changes on consumers.

## File Structure
The repository has the following key directories and files:

- **bin/**: Contains executable scripts for running semantic-release.
- **docs/**: Documentation for usage, extending, recipes, and developer guides.
- **lib/**: Core library code with modules for branches, definitions, plugins, and utility functions.
- **test/**: Test suite including unit tests, integration tests, and end-to-end tests.
- **.github/**: GitHub-specific configuration files like workflows and issue templates.

## How to Run Tests
The project uses AVA as its test runner. You can run the tests using the following commands:

```bash
# Run all tests (linting + unit + integration + e2e)
npm test

# Run only unit tests
npm run test:unit

# Run only integration tests
npm run test:integration

# Run only end-to-end tests
npm run test:e2e
```

## Key Files
- **cli.js**: Command-line interface for the semantic-release tool.
- **index.js**: Main entry point that orchestrates the release process.
- **package.json**: Contains project metadata, dependencies, and scripts.

## How It Works
1. **Commit Message Format**: Uses Angular commit message conventions to determine release types (patch, minor, major).
2. **CI Integration**: Meant to be executed in a CI environment after every successful build on the release branch.
3. **Release Steps**:
   - Verify conditions
   - Get last release
   - Analyze commits
   - Generate notes
   - Create Git tag
   - Prepare and publish

## Requirements
- Git repository hosting
- Continuous Integration service with secure credentials setup
- Node.js installed in the CI environment

## Documentation
For more detailed information, see the [README.md](https://github.com/semantic-release/semantic-release/blob/main/README.md) file or the documentation in the `docs/` directory.

