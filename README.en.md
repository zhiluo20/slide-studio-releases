<p align="center">
  <img src="showcase/slide-studio.png" width="94" alt="Slide Studio">
</p>

<h1 align="center">Slide Studio · 意映工坊</h1>

<p align="center"><a href="https://www.mecury.co.uk/slide-studio/"><strong>Visit the Slide Studio website ↗</strong></a></p>

<p align="center"><strong>Rethink what a presentation can be</strong></p>
<p align="center">Design animations the way you’d design a website. Rehearse like a director. When the room empties, revisit every question.</p>

<p align="center">
  <a href="#downloads"><img src="showcase/links/menu/en-download.svg" width="84" height="60" alt="Download"></a>
  <a href="templates/README.md#english" title="Featured templates"><img src="showcase/links/menu/en-templates.svg" width="84" height="60" alt="Templates"></a>
  <a href="assets/README.md#english" title="Motion assets"><img src="showcase/links/menu/en-motion.svg" width="84" height="60" alt="Assets"></a>
  <a href="#how-slide-studio-compares-with-powerpoint-and-keynote"><img src="showcase/links/menu/en-compare.svg" width="84" height="60" alt="Compare"></a>
  <a href="https://github.com/zhiluo20/slide-studio-sdk#readme"><img src="showcase/links/menu/en-sdk.svg" width="84" height="60" alt="SDK"></a>
  <a href="https://afdian.com/a/zhiluo20" title="Sponsor the developer on Afdian"><img src="showcase/links/menu/en-sponsor.svg" width="84" height="60" alt="Sponsor"></a>
  <a href="README.md"><img src="showcase/links/menu/en-english.svg" width="84" height="60" alt="简体中文"></a>
</p>

[![Slide Studio demo: text, particles and light appear in sequence](showcase/hero.webp)](https://cdn.jsdelivr.net/gh/zhiluo20/slide-studio-releases@3931819cd4c4b0edd145643684600e53113383f1/showcase/motion.mp4)

<p align="center"><a href="https://cdn.jsdelivr.net/gh/zhiluo20/slide-studio-releases@3931819cd4c4b0edd145643684600e53113383f1/showcase/motion.mp4"><strong>▶ Watch the demo</strong></a> · <a href="https://raw.githubusercontent.com/zhiluo20/slide-studio-releases/3931819cd4c4b0edd145643684600e53113383f1/showcase/motion.mp4">Download MP4</a> · 20 seconds / 1080p / No audio</p>

Imagine you’re pitching a festival of lights. Ask AI to help shape the story, then choose the colors of the sunset, tilt the halo and time the title’s entrance yourself. In Stage Mode, take a seat off to one side. Is the text big enough to read? After the talk, put the audience’s questions next to the answers you gave and see what you could explain more clearly next time.

![Editing the Afterglow lighting proposal on Mac, with individually editable slides in the left sidebar](showcase/editor.jpg)

## Downloads

<table align="center">
  <tr>
    <td align="center" width="23%"><a href="https://github.com/zhiluo20/slide-studio-releases/releases/download/v1.0.0-20/Slide-Studio-1.0.0-20.dmg"><img src="showcase/links/macos-name.svg" height="40" alt="macOS"><br><strong>DMG</strong></a></td>
    <td align="center" width="23%"><a href="#release-status"><img src="showcase/links/ipados-name.svg" height="40" alt="iPadOS"><br><strong>App</strong></a></td>
    <td align="center" width="29%"><a href="#release-status"><img src="showcase/links/windows-name.svg" height="40" alt="Windows"><br><strong>x64</strong></a></td>
    <td align="center" width="25%"><a href="#release-status"><img src="showcase/links/linux-tux.png" height="40" alt=""><br><strong>Linux®</strong></a></td>
  </tr>
</table>

<a name="release-status"></a>

**macOS 1.0.0 (20) is now available.** macOS 15 or later · Apple silicon and Intel. The installer is Apple notarized.

[Download DMG](https://github.com/zhiluo20/slide-studio-releases/releases/download/v1.0.0-20/Slide-Studio-1.0.0-20.dmg) · [SHA-256 checksum](https://github.com/zhiluo20/slide-studio-releases/releases/download/v1.0.0-20/Slide-Studio-1.0.0-20.dmg.sha256) · [Release notes](https://github.com/zhiluo20/slide-studio-releases/releases/tag/v1.0.0-20). iPadOS, Windows and Linux downloads are not yet publicly available.

Explore [two bilingual templates](templates/) and [30 motion assets you can download individually](assets/). Features and rendering may vary by platform.

## Web-style animation you can edit layer by layer

Reveal a line of text one character at a time, or sweep a beam of light behind a title. Use the timeline to sequence entrances and set transitions between slides. You can also build standalone components with HTML, CSS, JavaScript or GLSL. Change the wording or adjust a parameter without having to export the video again.

![Actual playback of Afterglow, combining gradients of light, motion trails and text](showcase/afterglow.webp)

| Text entrances | Particles and depth | Flowing backgrounds |
| :---: | :---: | :---: |
| ![Prism Reveal](assets/Slide%20Studio/Prism%20Reveal.webp) | ![Particle Halo](assets/Slide%20Studio/Particle%20Halo.webp) | ![Drifting Aurora](assets/Slide%20Studio/Drifting%20Aurora.webp) |
| [Prism Reveal](assets/Slide%20Studio/Prism%20Reveal.sldasset) | [Particle Halo](assets/Slide%20Studio/Particle%20Halo.sldasset) | [Drifting Aurora](assets/Slide%20Studio/Drifting%20Aurora.sldasset) |

## Start with a prompt, then make the design your own

> Turn this monthly report into a presentation for the product team. On the cover, use a ribbon of light to show how traffic rose and fell. Explain where the growth came from in a section of its own, then use one slide to propose next month’s experiment.

The AI assistant can turn your source material into an outline, lay out the slides and draft speaker notes. You can also ask it to edit just the text, chart or code animation you select. For example, ask it to make the background transparent without changing the timing, or to choose a more convincing way to compare the data in a chart. You can keep editing the result or undo the changes.

![Traffic Tides, a monthly analytics report, open for editing on the Mac canvas](showcase/story.jpg)

*Traffic Tides is an editable design example. It was not generated in one step from the prompt above.*

| Classroom · Exploring Circles | Tech talk · Offline First | Workshop · Where’s the Entrance? |
| :---: | :---: | :---: |
| ![A drawing compass, ruler and paper circle on separate editable layers](showcase/geometry.png) | ![An exploded axonometric view of the editor, queue and files](showcase/engineering.png) | ![An entrance marked on a folded neighborhood map](showcase/workshop.png) |

### Connect the models you use

Slide Studio has separate integrations for **OpenAI** and **DeepSeek**, each tailored to the provider’s request format, reasoning effort settings and tool calls. Choose a service and model in the app. Available features depend on your account and provider. Online model usage may incur charges.

![Model connection settings in Slide Studio, with OpenAI, DeepSeek and other providers](showcase/model-providers.jpg)

## Take a seat in the audience

Stage Mode puts your slides in a virtual venue with lighting, rows of seats and a sense of scale. Try reading the title from the side. Can you tell the items in the chart legend apart from the back row? Go straight back to the slide that needs work.

| From the center | From the side |
| :---: | :---: |
| ![The same slide viewed from a seat in the center](showcase/venue.png) | ![The stage, screen and seating viewed from the side](showcase/venue-side.png) |

## Keep your notes on your screen and the slides on theirs

With a separate screen for the audience, your presenter view shows a timer, the current slide, previews of the previous and next slides, and your notes. Advance animations and slides with a mouse, keyboard or touch. If you’re also recording the screen or sharing your main display, check what the audience can actually see before you show your notes or Q&A.

| Presenter view on iPad | Separate audience display |
| :---: | :---: |
| ![A test deck on a physical iPad showing speaker notes, navigation controls and previews of the previous and next slides](showcase/presenter.jpg) | ![The external display at the same moment, showing only Audience Slide A](showcase/audience.jpg) |

## Practice for an interview or review a talk

“How did you know the export button was the problem?” When an interviewer asks a follow-up like this, explain your reasoning first. Then compare your answer with the AI suggestion. You mentioned user feedback, but did you explain what changed after the fix?

| Live Q&A · Compare your answer with the AI suggestion | After the talk · Spot the evidence you left out |
| :---: | :---: |
| ![A sample interview question in the Q&A record](showcase/interview.png) | ![An AI suggestion and a review of the same question](showcase/review.png) |

The Q&A and review screenshots show the actual interface with simulated content. Use recording or AI assistance only with participants’ consent and when the rules of the session allow it. AI suggestions are recorded separately from what people actually said.

## Give credit to the people behind the design

Browse text effects, backgrounds and interactive elements in the Creative Center. When you add an asset with source information to a slide, Slide Studio brings together the available creator credits, sources of inspiration, links to the original work and license details. Click or tap **ⓘ** in the lower-right corner of the canvas to find the creator.

| Choose assets in the Creative Center | Trace an idea back to its source on the canvas |
| :---: | :---: |
| ![The Creative Center and presentation canvas](showcase/library.jpg) | ![The credits panel for the lighting proposal, with links to the creator and source](showcase/credits.jpg) |

[Browse the asset library](assets/) · [Check template credits and terms of use](templates/CREDITS.md) · Attribution does not grant permission. Follow the license for each asset.

## How Slide Studio compares with PowerPoint and Keynote

| Slide Studio | PowerPoint and Keynote |
| --- | --- |
| **Drafting**<br>Choose your model and edit the whole deck, individual slides or selected objects. | PowerPoint · [Create a presentation from a prompt or source material with Copilot](https://support.microsoft.com/en-us/powerpoint/copilot/create-a-new-presentation-with-copilot-in-powerpoint)<br>Keynote · [Create a presentation from an outline](https://support.apple.com/guide/keynote/tan317e80e8c/mac) |
| **Motion design**<br>Set object keyframes, animate with code, use shaders and carry backgrounds across slides. | PowerPoint · [Animation timing](https://support.microsoft.com/en-us/powerpoint/set-the-start-time-and-speed-of-an-animation-effect) and [Morph](https://support.microsoft.com/en-us/powerpoint/training/use-the-morph-transition-in-powerpoint)<br>Keynote · [Builds and Magic Move](https://support.apple.com/guide/keynote/tan700f60676/mac) |
| **Presenting live**<br>Rehearse from different seats in a virtual venue and use separate presenter and audience displays. | PowerPoint · [Presenter View](https://support.microsoft.com/en-us/powerpoint/training/use-presenter-view-in-powerpoint)<br>Keynote · [Customizable presenter display](https://support.apple.com/guide/keynote/present-on-a-separate-display-tana4da2681/mac) |
| **Presentation feedback**<br>Review questions, your actual answers and AI suggestions slide by slide. | PowerPoint · [Rehearsal and feedback with Speaker Coach](https://support.microsoft.com/en-us/powerpoint/rehearse-your-slide-show-with-speaker-coach)<br>Keynote · [Record and play back narration](https://support.apple.com/guide/keynote/record-presentations-tan81813d552/mac) |
| **Development and reuse**<br>Generate decks and assets with built-in credits using the SDK. Connect agents through a standalone MCP adapter. | PowerPoint · [Sequence animations with VBA](https://learn.microsoft.com/en-us/office/vba/api/powerpoint.sequence) and Office Add-ins<br>Keynote · [AppleScript and MCP for external agents (beta)](https://support.apple.com/guide/keynote/connect-external-agents-to-keynote-tan59af18df1/mac) |

This table compares common workflows. It isn’t a complete feature list, and a feature shown for one app may also be available in another. Availability varies by version, device, language, region and subscription. Some AI and agent features in Keynote require Apple Creator Studio. Access to Copilot in PowerPoint depends on your license.

## One presentation, several ways to build it

Text, shapes, images, charts, timelines and code components are separate objects. Edit them in the native app or ask an agent to change the structure of the presentation. Save the deck as a `.sld` file, or package a single element as a reusable `.sldasset` file with the parameters and source information the format supports.

<p align="center"><img src="showcase/architecture.png" alt="From credited assets made by designers and SDK interchange files to the native canvas, Stage Mode and offline HTML" width="440"></p>

### <img src="showcase/slide-studio-sdk.png" width="46" alt="SDK"> Slide Studio SDK

**[SDK 0.2.0](https://github.com/zhiluo20/slide-studio-sdk/releases/tag/v0.2.0)** · Use JavaScript, TypeScript or Python to generate editable presentations and reusable assets. Designers can include creator credits, license information, parameters and text slots with each asset, so the next person can adapt the design without losing the attribution.

| Lighting proposal · Brand Concept | Solid-color presentation · Business Brief |
| :---: | :---: |
| ![Preview of the Brand Concept presentation created with the SDK](showcase/sdk-identity.jpg) | ![Preview of the Business Brief presentation created with the SDK](showcase/sdk-brief.jpg) |

[Download the core package](https://github.com/zhiluo20/slide-studio-sdk/releases/download/v0.2.0/slidestudio-sdk-0.2.0.tgz) · [SHA-256 checksums](https://github.com/zhiluo20/slide-studio-sdk/releases/download/v0.2.0/SHA256SUMS) · [View the 24-slide example in Chinese](https://github.com/zhiluo20/slide-studio-sdk/blob/v0.2.0/README.zh-CN.md) · [Download native templates](templates/)

The SDK reads and writes the public `.sld` interchange format and `.sldasset` files. It cannot read or write protected presentations saved by the app, private presentation recordings or `.sldshow` files intended for native playback only.

### Connect Codex and other agents to your file workflow

**[Download the standalone MCP adapter](https://github.com/zhiluo20/slide-studio-sdk/releases/download/v0.2.0/slidestudio-mcp-0.2.0.tgz)** · Connect Codex, Claude Code or another compatible client over local stdio. You choose the working directory. The agent can create, inspect and exchange files there without taking over your editor window.

<p align="center"><img src="showcase/mcp.png" alt="Codex and compatible agents use the local MCP adapter to read and write presentations and assets in the directory you choose" width="440"></p>

[Configure MCP in Codex](https://developers.openai.com/codex/mcp/) · [Install and configure the adapter](https://github.com/zhiluo20/slide-studio-sdk/blob/v0.2.0/adapters/mcp/README.md) · The adapter comes with the matching version of the core package, so there’s no need to install it separately.

All screenshots show development builds. Model providers are identified for compatibility, not endorsement. Linux is a registered trademark of Linus Torvalds.

---

macOS and iPadOS are trademarks of Apple Inc. Windows is a trademark of the Microsoft group of companies. Tux © 1996 Larry Ewing, created with The GIMP. [Artwork credits](showcase/links/CREDITS.md)
