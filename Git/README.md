## ClearCase-to-Git Repository Modernization

Led repository refactoring to prepare ClearCase content for migration into Git and Artifactory.

### Repository classification

- Assessed ClearCase VOB content by file size, type, and age.
- Applied a 1 MB threshold: files below 1 MB were candidates for Git; larger files were routed to Artifactory repositories.
- Built a script to refactor and classify files for the appropriate destination.
- Used the script’s output as input to the process that placed ClearCase content into Git and Artifactory.

### Git hooks and merge controls

- Converted required ClearCase trigger logic into client-side Git hooks.
- Provided a wrapper that developers were required to use for Git operations, ensuring the hooks ran as part of the standard workflow.
- Added validation to the API merge endpoint. If the required check failed, the endpoint blocked the merge request from proceeding.
- This paired local checks with a merge-time control, so the merge endpoint remained the enforcement gate.

### Symlink management

- Created a CLI tool to manage symbolic links as part of the repository workflow.

### Engineering considerations

- Keep source code and smaller files manageable in Git while directing larger files to artifact storage.
- Preserve required repository controls when moving from ClearCase triggers to Git hooks.
- Validate refactored content and destination assignments during migration.

*This summary describes the approach without including internal code, repository names, or company-specific configuration.*
