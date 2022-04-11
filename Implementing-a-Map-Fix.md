*It is recommended readers see [Managing a Map Fix](https://github.com/rsource-open-source/map-fixes/wiki/Managing-a-Map-Fix) before continuing.*

# Introduction

Maintainers learn how to use the repository functions (GitHub Actions) to request downloadable Roblox files to use in Roblox Studio and implement relevant made changes and make changes to submit.

# Finding the Map

These are two given ways of finding maps.

## The Traditional Way

There are multiple ways to find a map and load it into Roblox Studio, the traditional way of doing this is either loading the Roblox file format in Studio by dragging it or looking for the published uncopylocked model in the Toolbox. But there are flaws in these processes:

1. Inconsistency
2. Time
3. \[and\] Security

There are usually different versions and duplicated/slightly altered maps in the toolbox, using the wrong one could backpaddled previously made changes or add potentially malicious changes unintentionally. The fact that already checked over maps would need to be checked again is a time waster, especially when loading a big map in where it would take too long to verify integrity or Roblox Studio is vulnerable to random crashes.

## The New Way

This repository gives maintainers an additional tool for searching and loading maps automatically. To use it, users must be an invited collaborator to the repository to trigger the cloud function.

## How to Use it

Under the [Actions](https://github.com/rsource-open-source/map-fixes/actions) tab, maintainers can view all the automatic/manual workflows the repository does. Each workflow has a title, these are the following that will be seen:

- Move Staging to Production
- Request Map Model
- Validate Project Structure

Using the `Request Map Model` workflow, use the Run Workflow button and it will prompt with 2 inputs.

### Input Map Name/ID
Users can either search by ID, which uses the StrafesNET API to find it (must be inserted as: `ID: {}` where `{}` is the map ID), or give the map name, this works both for the model name (ex. surf_enoch) or the display name (ex. Enoch). This is case sensitive and must be a 1:1 match, or else the search will fail to find the map.

### Input Diff (Optional)

Assuming it is successful, it will return a link to the map model link,

## How it Works