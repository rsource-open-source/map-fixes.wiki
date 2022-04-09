# Introduction
To publish things to the repository, maintainers should understand to follow a specific format in specific locations to keep a consistent organizational structure.

# Project Guidance
The following is a graph that represents the repository structure.
```
.github
production
└── [map].diff
staging
└── [map].diff
README.md
```
> Everything encapsulated in square brackets `[like this]` means there's one or more of the same structure with a different name.

## Ignore
The following should not be manually edited unless otherwise:
- `.github`: GitHub configurations.
- `production`: Map fixes present in the main game.

## Staging Folder
This folder consists of ready-to-go maps diffs with fixes. Maps that are not ready for production should be kept in a fork of the repository until done. (Make a pull request when done.)

Using base `.rbxl` or other Roblox model file formats would be too big for the repository and would reach the maximum repository size limit very fast.