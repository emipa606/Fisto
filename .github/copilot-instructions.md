.github/copilot-instructions.md

# Fisto - Fully Integrated Security Technotronic Officer Mod (Continued) GitHub Copilot Instructions

## Mod Overview and Purpose

Fisto is a RimWorld mod that adds a special Protectron to the game, inspired by the Fallout series. This mod enhances the gameplay experience by introducing a robot that can protect your colony and engage in hand-to-hand combat. The Protectron is proficient in combat as long as it is fed with plant matter like grass or hay. Additionally, it has a secondary, undisclosed feature that adds an extra layer of intrigue to the gameplay.

## Key Features and Systems

1. **Protectron**: A special Protectron robot that can protect your colony and engage in combat.
2. **Random Event**: A rare event that introduces the Protectron to your colony.
3. **Feeding System**: The Protectron requires plant matter to maintain its combat proficiency.
4. **Secondary Feature**: An undisclosed feature that is only activated under specific circumstances.
5. **Compatibility**: Save game compatibility is ensured.

## Coding Patterns and Conventions

- **Mod Structure**: The mod is organized into various folders, including `Defs`, `Source`, and `Textures`.
- **C# Files**: C# files are located in the `Source` folder and are responsible for defining various game mechanics, such as pawn kinds, thing definitions, and job drivers.
- **XML Files**: XML files are located in the `Defs` folder and define game elements like hediff definitions, body part definitions, and recipe definitions.
- **Harmony Patching**: Harmony patching is used to modify existing game mechanics to integrate the Protectron into the game.

## XML Integration

Fisto uses XML files to define various game elements. The following are the key XML files and their purposes:

- **BodyParts_Fisto.xml**: Defines the body parts of the Protectron.
- **Bodies_Fisto.xml**: Defines the bodies of the Protectron.
- **Hediff_fisto.xml**: Defines the hediffs associated with the Protectron.
- **Hediff_FistoBodyParts.xml**: Defines the hediffs associated with the body parts of the Protectron.
- **Recipes_FistoSurgery.xml**: Defines the recipes related to the Protectron's surgery.

## Harmony Patching

Harmony patching is used to modify existing game mechanics to integrate the Protectron into the game. The following are some common harmony patches used in Fisto:

- **PawnKindDefOf**: Defines the Protectron as a pawn kind.
- **ThingDefOf**: Defines the Protectron as a thing.
- **CompProperties_FistoServices**: Defines the properties of the Protectron's services.
- **JobDriver_AquireServices**: Defines the job driver for the Protectron's services.
- **CompFistoServices**: Defines the component for the Protectron's services.

## Suggestions for Copilot

1. **C# File Naming**: Use descriptive names for C# files, such as `PawnKindDefOf.cs` and `ThingDefOf.cs`.
2. **XML File Naming**: Use descriptive names for XML files, such as `BodyParts_Fisto.xml` and `Hediff_fisto.xml`.
3. **Code Comments**: Add comments to your code to explain the purpose of each section.
4. **Code Formatting**: Use consistent code formatting to improve readability.
5. **Error Handling**: Add error handling to your code to ensure stability.
6. **Testing**: Test your code thoroughly to ensure compatibility with other mods and RimWorld updates.

By following these guidelines, you can help ensure the success of the Fisto mod and contribute to the broader RimWorld modding community.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

