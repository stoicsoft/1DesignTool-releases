<p align="center">
  <a href="https://1designtool.com"><img src="images/banner.png" alt="1DesignTool: Describe the design. Your agent makes it as real files." width="100%"></a>
</p>

<h1 align="center">1DesignTool</h1>

<p align="center"><strong>Describe what you want, and the coding agent you already use designs it as real files you can watch, steer and keep.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1DesignTool-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1DesignTool-releases?label=latest&color=8A5A2B"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows-8A5A2B">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1DesignTool-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1designtool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1designtool.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1DesignTool-releases/issues">Report an issue</a>
</p>

---

1DesignTool is a local design studio for macOS and Windows. You write a brief and pick a template, and the coding CLI you already have installed (Claude Code, Codex, Cursor Agent or one of 15 others) builds it as files in a folder on your disk, with a live preview beside the conversation. You keep talking to it, point at elements, compare variants and export. Every run writes a plan first and ends at a check gate that passes or fails.

- **The artifact is files, not a proprietary document.** HTML, CSS and JS, plus GLB, STL and the other formats the 3D, CAD and sprite types produce, in a normal folder. They open in any browser and belong in git.
- **The engine is your local CLI.** 1DesignTool ships no model and sells no credits. Your existing agent subscription does the designing.
- **Buy once, no account.** A free tier with no time limit, then a one-time Pro license. Projects, previews, templates and design systems work offline.

## Download

<!-- release:download -->
**Latest: [v1.25.0](https://github.com/stoicsoft/1DesignTool-releases/releases/tag/v1.25.0)**, released December 5, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1DesignTool_1.25.0_aarch64.dmg`](https://github.com/stoicsoft/1DesignTool-releases/releases/download/v1.25.0/1DesignTool_1.25.0_aarch64.dmg) | 47 MB |
| macOS, Intel | [`1DesignTool_1.25.0_x64.dmg`](https://github.com/stoicsoft/1DesignTool-releases/releases/download/v1.25.0/1DesignTool_1.25.0_x64.dmg) | 48 MB |
| Windows installer | [`1DesignTool_1.25.0_x64-setup.exe`](https://github.com/stoicsoft/1DesignTool-releases/releases/download/v1.25.0/1DesignTool_1.25.0_x64-setup.exe) | 30 MB |
| Windows, MSI (managed installs) | [`1DesignTool_1.25.0_x64_en-US.msi`](https://github.com/stoicsoft/1DesignTool-releases/releases/download/v1.25.0/1DesignTool_1.25.0_x64_en-US.msi) | 43 MB |
<!-- /release:download -->

On a Mac, pick the `aarch64` DMG for Apple silicon (M1 and later) or the `x64` DMG for Intel. The Mac app is signed and notarized by Apple. On Windows, use the setup `.exe`; the `.msi` is for managed deployment such as Group Policy or Intune. The Windows installers are not code-signed yet, so SmartScreen may warn the first time: choose **More info**, then **Run anyway**. The `.app.tar.gz` files are what the in-app updater downloads, not manual installs. There is no Linux build today.

Older versions are on the [Releases](https://github.com/stoicsoft/1DesignTool-releases/releases) page.

<!-- release:notes -->
## What's new in 1.25.0

- **Updates download by themselves.** When 1DesignTool finds a new version, it downloads it in the background and installs it when you quit. **Restart to update** installs it at once.
- **Only versions you can use.** A version you skipped, or one your license does not cover, is never downloaded.
- **Your choice.** Turn it off in Settings → Updates → Download updates automatically.
- **More frequent checks.** While the app stays open, it looks for updates every 6 hours.
- **On a Mac,** it downloads by itself only when 1DesignTool can be updated without asking for your password; otherwise, install from the update dialog as before.

Recent releases:

- **1.24.3:** Mistral Vibe and DeepSeek Harness join the agent picker. The MCP entry agents use is now `stoicsoft_1designtool`, and existing `onedesigntool` entries move over by themselves, with backups.
- **1.23.0:** an outside agent calling 1DesignTool over MCP can run the design on its own sign-in (Claude Code, Codex or Cursor Agent).
- **1.22.0:** 1MarketingTool can ask 1DesignTool for a campaign's thumbnails, artwork and character looks (Beta).

[Full release notes](https://github.com/stoicsoft/1DesignTool-releases/releases/tag/v1.25.0)
<!-- /release:notes -->

## Features

### Make

- **Brief to folder.** Your agent writes the design into a project folder on your disk, and the live preview updates on every save. Export is the folder.
- **Design types.** Website, interactive 3D website, mobile app, UI mockups, wireframe, slides, document, résumé, research report, HTML email, brand kit, infographic, animation, character design, 3D object, 3D World, CAD parts, pixel sprite, diagram and map, each with its own output.
- **18 coding agents.** Claude Code, Codex, Cursor Agent, Grok Build, OpenCode, Antigravity, Qwen Code, Kimi Code, Amp, Devin, Cline, Hermes Agent, Pi, Oh My Pi, Kiro CLI, Aider, Mistral Vibe and DeepSeek Harness. 1DesignTool finds the ones on your PATH; no API key to paste.
- **3D you can export and walk through.** 3D objects with named parts export GLB and OBJ. 3D World turns photos, a floor plan or a link into a place you walk through in first person. "Open in 1DesignTool" on a model in the [free 3D library](https://1designtool.com/3d) brings it into a new project.
- **Diagrams and maps.** 28 diagram types, optionally grounded in your code, with import from Mermaid, D2, PlantUML, DBML, SQL and more. Maps turn a list of locations into a store locator that runs offline.
- **Pixel sprites.** Indexed pixel art in a built-in editor, exported as sprite sheets with Aseprite-compatible JSON, GIF, Godot SpriteFrames and more.

### Steer

- **Point and say.** Click an element in the preview and say what to change. Adjust accent, radius and padding in Tweaks, compare variants in lanes or blind, and restore or fork any earlier turn from History.
- **Preview controls.** Narrow, medium and wide viewports side by side, zoom from 25% to 400%, a present mode, and a right-click menu to open the frame in its own window, copy it as an image or download it.
- **A gate that says pass or fail.** Each run picks one of 17 visual directions, writes its design plan before any HTML, and ends with lint, layout, contrast and contact-sheet checks.
- **Your real codebase.** Link a repo and design on its real screens. Every edit is verified as applied or rolled back with a reason, on an isolated branch you review before you adopt it.

### Connect

- **An MCP server for your agents.** Through `stoicsoft_1designtool`, an agent in another app can create projects, start design turns, screenshot the preview, run the gate, apply verified edits and export artboards. Access is granted per credential and per project in Settings → MCP access.
- **Works with other StoicSoft apps.** 1MarketingTool can request a campaign's designs (Beta), and "Send to 1VideoTool" turns a design into video material.

## Screenshots

**The demo.**

[![Watch the 1DesignTool demo](https://img.youtube.com/vi/KALL3l06ffM/maxresdefault.jpg)](https://www.youtube.com/watch?v=KALL3l06ffM)

▶︎ **[Watch the demo](https://www.youtube.com/watch?v=KALL3l06ffM)**

**Start with a brief.** A template sets the kit, the viewer and the check gate for the project; the agent and design system are picked right on the composer.

![The 1DesignTool home screen: a brief box with agent, design system and variant pickers, above a grid of templates](images/home.jpg)

**Watch it build, then keep talking.** The conversation runs on the left and the result stays live on the right: desktop, tablet or phone, at any zoom.

![A design conversation beside a live document result](images/conversation.jpg)

**Real web pages, not mockups of them.** An interactive 3D site, rendered live in the result panel.

![A kayak workshop site with an interactive clay-rendered hull in the result panel](images/3d-website.jpg)

**Inspect and export the scene.** Pick a part, focus it, pin a comment, switch between beauty, clay, silhouette, wireframe and explode views, then export GLB, PNG or OBJ.

![The 3D inspector showing the parts tree, the selected part and GLB/PNG/OBJ export buttons](images/scene-inspector.jpg)

**Phone screens.** The phone viewport with a full iOS concept across three screens.

![Three iPhone screens of a plant care app concept](images/mobile-app.jpg)

**Interface mockups.** Multi-window app concepts, laid out and annotated.

![Three macOS settings windows of a backup app concept](images/ui-mockups.jpg)

**Wireframes.** Lo-fi flows with numbered annotations and step markers.

![A three-screen lo-fi checkout wireframe with annotations](images/wireframe.jpg)

**Documents.** Typeset pages that stay editable files on your disk.

![A typeset engineering RFC rendered in the result panel](images/document.jpg)

## Updates

1DesignTool updates itself. It reads `latest.json` from the latest release and verifies each update's `.sig` signature against a key built into the app before installing, so a tampered bundle is refused. Since 1.25.0, a new version downloads in the background and installs when you quit. Only published releases are served; drafts are not.

## System requirements

- **macOS:** 13 Ventura or later, on Apple silicon or Intel.
- **Windows:** Windows 10 version 1803 or later, 64-bit.
- **An agent:** at least one of the supported coding CLIs installed and signed in.

## Pricing

- **Free, with no time limit:** 150 prompts, 50 projects at a time, 3 versions per project, 4 variants, 3 design systems, unlimited code export and 50 watermarked renders. Live preview, codebase projects and your own agent CLIs are included.
- **Pro, one payment:** $29 for one machine, $59 for three or $89 for five. Every cap is lifted and the watermark is gone. 12 months of updates are included, and you keep your licensed version forever. A StoicSoft bundle key (SS-…) also activates Pro.

Details on [1designtool.com](https://1designtool.com/#pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1DesignTool-releases/issues)
- **Feedback:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
