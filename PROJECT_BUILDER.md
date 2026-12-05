# AI Project Builder

NOVA includes a first-stage AI Project Builder for creating and maintaining multi-file projects through natural-language requests.

## Current capabilities

- Create project folders and source files using the existing filesystem access mode.
- Inspect a bounded project file tree while skipping common dependency, build, and version-control folders.
- Read relevant source files and make requested edits.
- Create timestamped backups before replacing existing files through the project editing tool.
- Run limited, non-executing checks:
  - Python syntax parsing (without executing the file).
  - JavaScript syntax checking with Node.js when Node is installed.
  - Basic HTML parsing.
  - Basic CSS brace matching.
- Open an HTML file in the default browser for preview.

## Example requests

- "Create D:\\Projects\\portfolio with an HTML page, CSS, and JavaScript."
- "Inspect D:\\Projects\\portfolio and explain how the files are connected."
- "Change the navigation style and make the page responsive."
- "Check the syntax of app.js and tell me what failed."
- "Open index.html in my browser."

## Access and safety boundaries

- Limited Access confines file operations to the NOVA workspace.
- Full User Access follows the permissions of the Windows account running NOVA. It does not grant administrator privileges.
- Existing files are not replaced unless the user requested the edit. The project write tool saves a timestamped backup before replacing a file.
- This version does not provide arbitrary terminal or PowerShell access, install packages, execute project scripts, or delete files.
- Static checks are not a substitute for running and testing the application in its intended environment.
- Do not use NOVA to open or run projects from untrusted sources.

## Planned improvements

Possible next stages include a project workspace panel, diff preview and approval before edits, richer test runners, and controlled development-server management.
