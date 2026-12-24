# GitHub Copilot Instructions for BioSculptingPlus (Continued)

## Mod Overview and Purpose

**BioSculptingPlus (Continued)** is an update to the original BioSculpting mod for RimWorld. The mod enhances the functionality of the biosculpter pod by introducing new cycles that can alter pawns' traits, beauty, and other attributes. It also provides a configuration menu to enable or disable these cycles and adjust their settings.

## Key Features and Systems

- **Beauty Cycle**: Increases a pawn's beauty levels from "Staggeringly ugly" to "Beautiful."
- **Aging Cycle**: Increases a pawn's age by 1 (configurable).
- **Voice Cycle**: Removes one of the pawn's traits per cycle.
- **Tough Cycle**: Makes the pawn tougher.
- **Immunity Cycle**: Increases the pawn's immunity traits from "Sickly" to "Super-Immune."

All cycles can be enabled/disabled from the mod's configuration menu, and users can set custom cycle times and nutrition requirements. The mod requires the "Faster Biosculpter Pod" dependency to function properly.

## Coding Patterns and Conventions

### C# Code Structure

- **BioSculptingPlusMod.cs**: Contains the main mod class (`BioSculptingPlusMod`) and settings window logic (`DoSettingsWindowContents`, `SettingsCategory`).
- **BioSculptingPlusSettings.cs**: Handles settings management (`ApplySettings`, `DoWindowContents`, `ExposeData`).
- **BioSculptingPlusModOnStart.cs**: Initialization logic for the mod on start.
- **CompBiosculpterPod_AgeIncreaseCycle.cs**: Handles the logic for the age increase cycle.
- **CompBiosculpterPod_ImmunityCycle.cs**: Handles the logic for the immunity cycle.

### XML Integration

XML files are used to define patches for the biosculpter cycles. Each cycle has its own XML file, located in the `1.7\Patches` directory.

- **BiosculpterCycle_Aging.xml**: Patch for the aging cycle.
- **BiosculpterCycle_Beauty.xml**: Patch for the beauty cycle.
- **BiosculpterCycle_Immunity.xml**: Patch for the immunity cycle.
- **BiosculpterCycle_Tough.xml**: Patch for the tough cycle.
- **BiosculpterCycle_Voice.xml**: Patch for the voice cycle.

### Harmony Patching

Harmony is used for patching existing RimWorld code to add new functionality. The mod uses Harmony to integrate its custom cycles into the biosculpter pod's existing behavior.

## Suggestions for Copilot

### General Suggestions

- **Follow Coding Conventions**: Use consistent naming conventions and coding styles to maintain readability and consistency.
- **Implement XML Patches**: When creating new cycles, ensure that the corresponding XML patches are correctly implemented to integrate with the biosculpter pod.
- **Use Harmony Patching**: When modifying existing RimWorld behavior, use Harmony to avoid conflicts with other mods and to ensure compatibility with future RimWorld updates.
- **Testing**: After implementing new features, thoroughly test them to ensure they work as expected and do not introduce any bugs.

### Specific Suggestions

- **Add New Cycles**: Suggest adding new cycles that modify pawns' attributes or behaviors in interesting ways.
- **Improve UI/UX**: Suggest improvements to the configuration menu to make it more user-friendly and intuitive.
- **Optimize Performance**: Suggest optimizing the performance of the mod to ensure it runs smoothly without affecting the game's frame rate.

By following these guidelines and suggestions, you can contribute to the development of BioSculptingPlus (Continued) and enhance the modding experience for RimWorld players.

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
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

