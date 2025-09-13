# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a VS Code color theme extension called "Tokyo Retro" that provides a dark theme with retro-inspired color palette featuring warm browns, muted greens, and amber accents.

## Development Commands

### Testing the Theme
- Press `F5` in VS Code to open a new Extension Development Host window with the theme loaded
- Use `Ctrl+K Ctrl+T` (or `Cmd+K Cmd+T` on Mac) to open the color theme picker and select "Tokyo Retro"
- Changes to the theme file are automatically applied to the Extension Development Host window

### Building and Publishing
- Install vsce if needed: `npm install -g @vscode/vsce`
- Package extension: `vsce package`
- Publish extension: `vsce publish`

## Project Structure

The theme is defined entirely in a single JSON file:
- `themes/tokyo-retro-color-theme.json` - Contains all color definitions for the UI and syntax highlighting

Key configuration:
- `package.json` - Extension manifest that registers the theme (note: path in contributes.themes needs correction from "./themes/Tokyo Retro-color-theme.json" to "./themes/tokyo-retro-color-theme.json")

## Important Notes

- The theme file name in package.json doesn't match the actual file name (should be "tokyo-retro-color-theme.json" not "Tokyo Retro-color-theme.json")
- No build step or dependencies required - this is a pure theme extension
- Theme uses "vs-dark" as base theme type