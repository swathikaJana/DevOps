## ClearCase-to-Git Repository Modernization

Led repository refactoring to prepare ClearCase content for migration into Git and Artifactory.

### Repository classification

- Assessed ClearCase VOB content by file size, type, and age.
- Applied a 1 MB threshold: files below 1 MB were candidates for Git; larger files were routed to Artifactory repositories.
- Built a script to refactor and classify files for the appropriate destination.
- Used the script’s output as input to the process that placed ClearCase content into Git and Artifactory.

### Workflow enforcement

- Reviewed existing ClearCase triggers and converted the required controls into Git hooks.
- Implemented the hooks in Git repositories to enforce repository policies and permissions.

### Symlink management

- Created a CLI tool to manage symbolic links as part of the repository workflow.

### Engineering considerations

- Keep source code and smaller files manageable in Git while directing larger files to artifact storage.
- Preserve required repository controls when moving from ClearCase triggers to Git hooks.
- Validate refactored content and destination assignments during migration.

*This summary describes the approach without including internal code, repository names, or company-specific configuration.*
