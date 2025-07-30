# .github/copilot-instructions.md

## Mod Overview and Purpose

The "Fisto Services" mod for RimWorld expands the game's mechanics by introducing a new system of services provided by specific pawns. This mod aims to enhance the interaction dynamics and resource management aspects of the game, offering players additional strategic options and gameplay variety.

## Key Features and Systems

- **Fisto Services Mechanic:** Introduces a new type of service that pawns can acquire, managed through a custom job system.
- **Incident Management:** Includes the `IncidentWorker_FistoPasses` class to handle special event occurrences related to these services.
- **Job Management:** Adds new job definitions and drivers, like `JobDriver_AquireServices`, to facilitate the acquisition and management of Fisto Services within the game.
- **Custom Components:** Utilizes component-based architecture to extend in-game objects with new behaviors through `CompFistoServices` and associated properties.

## Coding Patterns and Conventions

- **Class Naming:** Uses PascalCase for class names (e.g., `CompFistoServices`).
- **Method Naming:** Methods follow camelCase for private methods and are typically prefixed with a verb indicating their action (e.g., `TryFindEntryCell`).
- **Namespace Management:** Ensure appropriate namespaces are in use for organizing types and avoiding conflicts.
- **Comments and Documentation:** Follow XML documentation comments for public classes and methods for better integration with IntelliSense and Copilot suggestions.
- **Error Handling:** Implement consistent error handling throughout the codebase to maintain robustness.

## XML Integration

- **Patch Management:** XML files are used to define new JobDefs and PawnKindDefs. These XML definitions should be well-documented and correctly named to reflect their role in the mod.
- **Configuration:** Use XML files to manage configurations related to Fisto Services, ensuring that the XML is structured and adheres to RimWorld's modding standards.

## Harmony Patching

- **Modifying Game Behavior:** Utilize Harmony for injecting custom behavior into the RimWorld codebase without altering the original game files.
- **Patching Conventions:** Ensure that patches are isolated and reversible. Document each patch clearly, explaining its purpose and the original method it affects.
- **Debugging and Testing:** Leverage Harmony’s tools for debugging patches and ensure that the mod functions correctly alongside other mods.

## Suggestions for Copilot

- **Pattern Recognition:** Utilize Copilot's ability to recognize and suggest class and method patterns based on other parts of the mod. For instance, suggesting additional methods within classes like `IncidentWorker` or `JobDriver` can be beneficial.
- **Code Completion:** Depend on Copilot for code completion in repetitive coding tasks, such as method implementations for utility classes.
- **Error Hinting:** Leverage Copilot to identify potential errors or suggest alternative implementations that conform to best practices within the RimWorld modding environment.
- **Refactor Assistance:** Use Copilot for suggesting refactors that improve code clarity and maintainability, such as extracting reusable methods or optimizing existing logic.

By following this guide, you can ensure a structured approach to expanding the "Fisto Services" mod via GitHub Copilot, maintaining high standards of code quality and mod functionality.
