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

<p align="center"><img src="images/home.jpg" alt="The 1DesignTool home screen: a brief box with agent, design system and variant pickers, above a grid of templates and the list of design conversations" width="100%"></p>
<p align="center"><sub><b>Start with a brief.</b> Pick a template, an agent and a design system on the composer, and the project gets its own folder on your disk.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/conversation.jpg" alt="A design conversation on the left beside a live typeset document in the result panel" width="380"><br><sub><b>Conversation and live result.</b> The agent's turns run on the left and the result stays live on the right at any viewport and zoom.</sub></td>
    <td width="50%" valign="top"><img src="images/3d-website.jpg" alt="A kayak workshop website with an interactive clay-rendered hull in the result panel" width="380"><br><sub><b>Interactive 3D website.</b> A real web page with a 3D model you can turn, rendered live in the result panel.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/scene-inspector.jpg" alt="The 3D inspector with view modes, the parts tree, the selected part and GLB, PNG and OBJ export buttons" width="380"><br><sub><b>3D inspector.</b> Pick a part, switch between beauty, clay, silhouette, wireframe and explode views, and export GLB, PNG or OBJ.</sub></td>
    <td width="50%" valign="top"><img src="images/mobile-app.jpg" alt="Three iPhone screens of a plant care app concept in the phone viewport" width="380"><br><sub><b>Mobile app.</b> A full iOS concept across three phone screens.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/ui-mockups.jpg" alt="Three macOS settings windows of a backup app concept laid out side by side" width="380"><br><sub><b>UI mockups.</b> Multi-window app concepts, laid out side by side.</sub></td>
    <td width="50%" valign="top"><img src="images/wireframe.jpg" alt="A three-screen lo-fi checkout wireframe with numbered annotations" width="380"><br><sub><b>Wireframe.</b> Lo-fi flows with numbered annotations and step markers.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/document.jpg" alt="A typeset engineering RFC rendered in the result panel" width="380"><br><sub><b>Document.</b> Typeset pages that stay editable files in the project folder.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/09-coding-agents.jpg" alt="Settings, Agents: the coding agents found on this machine, such as Claude Code, Codex, Grok Build, Cursor Agent and OpenCode, with their versions, paths and Ready status" width="380"><br><sub><b>Coding agents.</b> Settings lists the coding agents found on your PATH with their versions and paths, with no API key to paste.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/10-point-and-comment.jpg" alt="Two comment pins on elements of a live page and the Comments panel with a Send to agent button" width="380"><br><sub><b>Point and say.</b> Pin a comment on any element in the preview and send it to the agent as the next change.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/11-variant-lanes.jpg" alt="Three design options, A, B and C, side by side in lanes with their direction, build time and a Compare button" width="380"><br><sub><b>Variants in lanes.</b> Several directions are built side by side, and you compare them before picking one.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/12-history-and-checks.jpg" alt="A design turn with its design checks for contrast, text size and hit targets, beside the History drawer with Restore and Fork for a version" width="380"><br><sub><b>Checks and history.</b> Each turn ends with design checks that pass or fail, and any version can be restored or forked from History.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/13-viewports.jpg" alt="The same page shown at narrow, medium and wide viewports side by side in the result panel" width="380"><br><sub><b>Viewports side by side.</b> Narrow, medium and wide widths of the same page at once.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/14-codebase-branch-review.jpg" alt="A Changes dialog comparing a worktree branch with main: one commit, two changed files and the diff of App.tsx" width="380"><br><sub><b>Your real codebase.</b> Edits land on an isolated branch, and you review the commits and diff before you merge them.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/15-mcp-caller-sign-in.jpg" alt="A design started over MCP from Claude Code, with the brief in the chat tagged with the caller's sign-in, beside the live result" width="380"><br><sub><b>MCP from another agent.</b> A design started from Claude Code over MCP, run on the calling agent's own sign-in.</sub></td>
  </tr>
</table>

<p align="center"><a href="https://www.youtube.com/watch?v=KALL3l06ffM"><b>Watch the demo</b></a> on YouTube.</p>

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
