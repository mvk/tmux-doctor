# tmux-tpm-plugin-doctor

A doctor for your tmux plugins, inspired by `brew doctor`. This tool helps you diagnose and fix issues with your tmux and tpm plugin setup.

## The Problem

The tmux plugin ecosystem, while incredibly useful, currently lacks two key features that often lead to a frustrating user experience:

1. **Keyboard Shortcut Conflicts:** There is no mechanism to detect when a keybinding is already in use, either by tmux itself, another plugin, the terminal, or the underlying shell. This leads to confusing behavior and requires manual debugging to find the source of the conflict.
2. **Plugin Versioning:** Without a standardized way to manage plugin versions, updates can unexpectedly break a user's configuration. It's difficult to pin a plugin to a specific version that is known to be stable.

This project aims to address these problems.

## Short-Term Vision: Problem Detection

The immediate goal is to provide a diagnostic tool that can detect and report on existing problems in a user's environment. This involves three steps:

1. **Detection:** The tool will inspect the user's configuration to find:
    * **Keybinding Conflicts:** It will identify overlapping keyboard shortcuts between the shell, terminal emulator, tmux, and all installed plugins.
    * **Configuration Issues:** It will look for common misconfigurations and deprecated settings.

2. **Visualization:** The tool will present the detected issues in a clear and understandable report, showing:
    * Which keybindings are conflicting and what they are mapped to.
    * Where the conflicting or problematic configurations are defined.

3. **Suggestion:** For each detected problem, the tool will provide concrete suggestions for how to resolve it, such as which keybindings to change or which configuration files to edit.

## Long-Term Vision: Problem Prevention

The long-term vision is to move from detection to prevention. We aim to create a set of APIs and hooks for TPM that would allow for a more robust plugin management experience.

* **Pre- and Post-Install/Update Hooks:** A `tpm` companion tool would manage plugins and could run checks *before* installing or updating a plugin.
* **API for Plugins:** This would allow plugins to declare their dependencies, required versions, and keybindings in a structured way. This metadata could be used by the tool to prevent conflicts from ever happening.
* **Version Management:** Introduce a simple, opt-in versioning syntax (e.g., using Git tags) that allows users to lock plugins to specific versions in their `.tmux.conf`.

## Roadmap

* The development plan is organized into a series of tasks, which you can find in the [Roadmap](https://github.com/users/mvk/projects/4) project.
* Project issues are under: [Issues](https://github.com/mvk/tmux-tpm-plugin-doctor/issues)

## Code Quality

This project is committed to high-quality shell scripting. We will use the following tools to maintain our code:

* **[shellcheck](https://www.shellcheck.net/):** A static analysis tool for shell scripts.
* **[shfmt](https://github.com/mvdan/sh):** A shell script formatter.
* **[bats](https://github.com/bats-core/bats-core):** A testing framework for Bash.

All code will be checked and formatted before being committed.
