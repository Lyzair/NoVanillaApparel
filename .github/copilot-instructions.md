# GitHub Copilot Instructions for "No Vanilla Apparel" Mod Project

Welcome to the "No Vanilla Apparel" RimWorld modding project. This document provides instructions and guidelines for using GitHub Copilot effectively in our project.

## Mod Overview and Purpose

The "No Vanilla Apparel" mod is designed to enhance gameplay by removing all vanilla apparel from RimWorld. Its primary objective is to ensure that no vanilla apparel items spawn or are available for crafting, thereby encouraging the use of modded apparel items only. This is especially beneficial for players who prefer a more customized or thematic gameplay experience, purely utilizing mod-added apparel.

## Key Features and Systems

- **No Vanilla Apparel Spawning**: The mod iterates through all existing apparel items and sets their properties to values that prevent them from spawning.
- **Recipe Restrictions**: Mod ensures that vanilla apparel cannot be crafted by any faction, keeping the focus on modded apparel.
- **Save and Start Compatibility**: Existing saves and scenario-starts remain unaffected; however, no new vanilla apparel should spawn once the mod is active.
- **Base-Class Integrity**: Apparel base classes remain unchanged to ensure compatibility with other mods that might use these classes.

## Coding Patterns and Conventions

- **Project Structure**: The C# files are structured within the `NoVanillaApparel` namespace to encapsulate all related functionality. 
- **Naming Conventions**: Classes and methods use PascalCase (e.g., `NoVanillaApparelMod`, `DoSettingsWindowContents`).
- **Method Purity**: Methods that alter game data are designed to minimize side-effects outside of intended functionality.

## XML Integration

- **Absence of XML Files**: Currently, the project doesn't utilize any XML defs, focusing purely on C# scripting for its functionality.

## Harmony Patching

- **Harmony Integration**: Utilize the Harmony library for patching methods if needed. Ensure patches are targeted and well-documented to prevent conflicts with other mods. 
- **Patch Location**: Any Harmony patches should be placed within their respective C# files, encapsulated in a `static` class and prefixed with `Patch`.

## Suggestions for Copilot

To maximize your use of GitHub Copilot in this project, consider the following suggestions:

1. **Use Descriptive Comments**: When writing new methods or classes, add detailed comments about their functionality. This helps Copilot suggest better and context-aware code completions.
  
2. **Leverage Copilot for Iterative Tasks**: When iterating over game objects or settings, allow Copilot to generate template code for loops and collections.
  
3. **Implementing Undo Operations**: If implementing changes to save data, prompt Copilot to suggest undo operations for better user experience.

4. **Error Handling**: Use Copilot to suggest robust error handling mechanisms, especially when dealing with game state changes.

5. **Explore Edge Cases**: Prompt Copilot for suggestions on handling edge cases, such as the absence of compatible mods when no vanilla apparel is present.

These guidelines and suggestions aim to streamline the development process while ensuring high code quality and mod functionality. Happy coding!

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

