# Zach Shallbetter

I’m a product and systems engineer, designer, and independent researcher. I run [Snack Studio](https://snackstud.io/) and write about human judgment and AI at [Judgment Machines](https://judgmentmachines.com/). My book in progress is [*The Last Undo*](https://judgmentmachines.com/books/the-last-undo).

[Portfolio](https://zachshallbetter.com) · [Products](#products) · [Demos](#interaction-and-design) · [Research](#research) · [Open source](#open-source) · [Writing](#writing) · [LinkedIn](https://www.linkedin.com/in/zachshallbetter/)

A red swatch can look exactly right on screen and still be wrong at the press. If the printer needs a separate ink, matching the red only gets you halfway there. That’s why [Adobe MCP](https://github.com/zachshallbetter/adobe-mcp/tree/main/packages/suite#tools) preserves spot inks when it copies swatches from Illustrator to InDesign.

**When work moves from one person or tool to another, what has to survive the trip?**

## Start here

- **[Fundamental Engine](https://github.com/zachshallbetter/fundamental-engine)** · Explore the [pattern gallery](https://fundamentalengine.com/patterns) to see how interface elements influence each other through a shared field.
- **[Creative MCP](https://github.com/zachshallbetter/creative-mcp)** · [Adobe MCP](https://github.com/zachshallbetter/adobe-mcp) lets agents move swatches between Illustrator and InDesign. [Blender MCP](https://github.com/zachshallbetter/blender-mcp-rs) lets them inspect a live scene, control the camera, and generate collision hulls.
- **[ACP Gateway](https://github.com/zachshallbetter/acp-gateway)** · Permission to push one commit to one branch shouldn’t cover the next push. The gateway checks the specific change against policy. The client or a required GitHub check enforces the decision.
- **[CUDA Compatibility](https://github.com/zachshallbetter/cuda-compatibility)** · My experimental adapter runs selected PyTorch CUDA 13 operations on older NVIDIA GPUs. [Follow a two-layer network on a Maxwell GPU](https://github.com/zachshallbetter/cuda-compatibility/blob/main/examples/sm52-mlp/README.md) and compare each operation’s output with the CPU result.

## Products

<img src="https://snackstud.io/favicon.svg" alt="" width="22" height="22" align="center"> <a href="https://snackstud.io/"><strong>Snack Studio</strong></a> makes apps for Mac and iPhone and builds interactive experiences for agencies.

<p>
  <a href="https://filesunwrapped.com"><img align="left" width="44" height="44" src="https://filesunwrapped.com/icon-96.png" alt=""><strong>Peel</strong></a> · Archives in Finder<br>
  Browse archives like folders and check whether a damaged archive can be recovered.
</p>

<p>
  <a href="https://bento.snackstud.io"><img align="left" width="44" height="44" src="https://bento.snackstud.io/apple-touch-icon.png" alt=""><strong>Bento</strong></a> · Coding agent setup<br>
  Keep rules, skills, and tools in Git. See what Claude Code, Codex, and Antigravity actually loaded.
</p>

<p>
  <a href="https://secretsinashell.com"><img align="left" width="44" height="44" src="https://secretsinashell.com/apple-touch-icon.png" alt=""><strong>Pistachio</strong></a> · Secrets management<br>
  Store secrets in iCloud Keychain and keep only references in your project files.
</p>

<p>
  <a href="https://ascent.guide/"><img align="left" width="44" height="44" src="https://ascent.guide/icon.png" alt=""><strong>Ascent</strong></a> · CAPM exam prep for iPhone<br>
  Practice with short lessons that adapt to your answers and see where to focus next.
</p>

[Install the Mac apps with Homebrew](https://github.com/SnackStudio/homebrew-tap) · [Get Ascent on the App Store](https://apps.apple.com/us/app/ascent-capm-exam-prep/id6783151738)

<details>
<summary><strong>Design notes</strong> · Handling edits in Peel and showing progress in Ascent</summary>

- **Peel** · On Monday you open `artwork.zip` and correct a print file. On Thursday another `artwork.zip` arrives. What should happen to your edits? [Who owns the second folder?](https://snackstud.io/journal/the-file-inside-the-archive/)
- **Ascent** · Your progress through a lesson changes how strongly it attracts particles. The density of the field reflects your exam readiness and study streak. Turn on Reduce Motion and the field switches off. [Read the Ascent case study](https://zachshallbetter.com/work/ascent)

</details>

<details>
<summary><strong>More from the studio</strong> · Terminals, household computing, and creative tools</summary>

- [Pretzel](https://zachshallbetter.com/work/pretzel) gives a Mac terminal a separate multiline composer. Its optional local agent waits for review before running a command or changing a file.
- [Jellybean](https://zachshallbetter.com/work/jellybean) is the interface to a household assistant. [Jar](https://github.com/zachshallbetter/jar) explores running it on a computer in the house.
- [Cleanplate](https://zachshallbetter.com/work/cleanplate) keeps rights and provenance with comics artwork so an export can include a record of what it contains.

</details>

## Interaction and design

<p>
  <a href="https://iqscb8r7qx1brxma.public.blob.vercel-storage.com/media/articles/sticker-effects/demo-0010fcfc0d.webm"><img align="left" width="144" src="https://iqscb8r7qx1brxma.public.blob.vercel-storage.com/media/articles/sticker-effects/hero.webp" alt="Watch three ways to peel a pizza sticker"></a>
  <strong><a href="https://zachshallbetter.com/work/sticker-effects">Sticker Effects</a></strong> · <a href="https://iqscb8r7qx1brxma.public.blob.vercel-storage.com/media/articles/sticker-effects/demo-0010fcfc0d.webm">Watch three ways to peel a sticker (23s)</a><br>
  The PNG’s outline sets the cut line. The direction you pull determines how the sticker curls.<br>
  <strong><a href="https://ui.snackstud.io/">Snack UI</a></strong> · <a href="https://github.com/zachshallbetter/snack-ui">React components</a><br>
  In <strong>Card States</strong>, flip the pizza card to show product details or confirm a deletion.
</p>

<p>
  <a href="https://iqscb8r7qx1brxma.public.blob.vercel-storage.com/media/articles/habitat/demo-700df3c620.webm"><img align="left" width="144" src="https://iqscb8r7qx1brxma.public.blob.vercel-storage.com/media/articles/habitat/hero.webp" alt="Watch a floating garden grow in Habitat"></a>
  <strong><a href="https://zachshallbetter.com/work/habitat">Habitat</a></strong> · <a href="https://iqscb8r7qx1brxma.public.blob.vercel-storage.com/media/articles/habitat/demo-700df3c620.webm">Watch the garden grow (30s)</a><br>
  The same field that draws pollen toward flowers steers rabbits away from predators.<br>
  <strong><a href="https://fundamentalengine.com/lab">Fundamental Engine Lab</a></strong> · <a href="https://github.com/zachshallbetter/fundamental-engine">Engine source</a><br>
  Switch from <strong>Attract</strong> to <strong>Swirl</strong> and watch the particle paths bend around the center.
</p>

## Research

**What counts as an interaction?** In [Foundations of Computational Interaction](https://github.com/zachshallbetter/foundations-of-computational-interaction), I’m investigating whether we can describe and measure interactions precisely enough to compare them across systems. A C implementation exercises a small part of the model. Whether the model improves prediction is an open question.

**What counts as agreement?** Three models can give the same answer because they all read the same source. My [Polymorphic Decision Protocol](https://github.com/zachshallbetter/polymorphic-decision-protocol) proposes a way to account for that overlap while leaving the decision with a person. The [toolkit and preprint](https://github.com/zachshallbetter/polymorphic-decision-protocol/releases/tag/v1.4.1) are available for review. The method still needs empirical validation.

<details>
<summary><strong>Meaning and representation</strong> · Interfaces, languages, and source code</summary>

- [Semantic Core](https://github.com/zachshallbetter/semantic-core) keeps a receipt, a warranty, and a repair invoice linked to the same dishwasher even when you move the files.
- [Semantic Expression System](https://github.com/zachshallbetter/semantic-expression-system) specifies what an interface must preserve when its appearance changes.
- [Reflective Rust](https://github.com/zachshallbetter/reflective-rust) explores what a program can say about its own structure. The repository separates the working runtime from proposed compiler features.
- [Reflective Index](https://github.com/zachshallbetter/reflective-index) answers “Who calls this function?” in Python and Swift projects and flags calls it couldn’t resolve.
- [PYDocs](https://github.com/zachshallbetter/pydocs) associates documentation with Python source without importing the code. [Text Diff Tool](https://github.com/zachshallbetter/text-diff-tool) uses one comparison engine across a browser, CLI, and API.

</details>

<details>
<summary><strong>Systems and measurement</strong> · Hardware, compression, and automation</summary>

- [BC-250 Platform](https://github.com/zachshallbetter/bc250-platform) distinguishes measurements on a physical board from simulations and findings in source code.
- [Isobar](https://github.com/zachshallbetter/isobar) is a pre-alpha compression testing project. You can run the gzip and Zstandard worker and inspect its fixtures.
- [Kinect-Node](https://github.com/zachshallbetter/Kinect-Node) streams depth, color, and body data from a Kinect v2 over a WebSocket.
- [MCP-Tools](https://github.com/zachshallbetter/MCP-Tools) is a local browser inspection toolkit for connecting an action to screenshots, console output, and network activity.

</details>

## Experiments

In [Dead Hand Poker](https://zachshallbetter.com/work/dead-hand-poker), I deal you two cards and leave them face down. Before you see your hand, you have to read the table. Who’s betting? From what position? What changed after the last card? At showdown, you get to see how well you read each player.

<details>
<summary><strong>More experiments</strong> · Motion, simulation, and illustration</summary>

- [CanDo Animator](https://zachshallbetter.com/work/cando-animator) estimates where the joints in a drawing belong, then rigs and animates the figure.
- [Reflection Madness](https://zachshallbetter.com/work/reflection-madness) gives a learning agent raycast sensors and a marble to steer down a procedural course.
- [Splatter](https://zachshallbetter.com/work/splatter) draws repeatable ink marks. [YumYum](https://github.com/zachshallbetter/yumyum) takes animated bites out of images and shapes.
- [Procedural Towers](https://github.com/zachshallbetter/procedural-towers) builds towers from shapes, materials, and decorations that vary with the environment.

</details>

## Where the motion comes from

In [2013](https://github.com/johnpolacek/superscrollorama/pull/25), I added a `reverse` option to Superscrollorama. I wanted to be able to scroll back up a page without necessarily playing an animation backwards. Moving the scrollbar back and undoing what happened on screen are two different decisions.

In [2024](https://github.com/zachshallbetter/Stateful-Elements/commit/00050964fddc4e68af2cde89f4f4e72370088ada), I built [Stateful Elements](https://github.com/zachshallbetter/Stateful-Elements) to let a DOM element hold its own state and tell other code when it changed.

By [2026](https://github.com/zachshallbetter/fundamental-engine/commit/afcd3f78e3d869248a10d6b8244017c11e477674), I was working on the [Fundamental Engine lab](https://fundamentalengine.com/lab). What happens when the rules for motion live in the space around an object? In Habitat, a flower only has to register as an attractor. The field determines the path of each passing grain of pollen.

## Open source

These are a few of my merged contributions to other projects.

- **Rust Clippy** · [Suggest `new()` in place of `with_capacity(0)`](https://github.com/rust-lang/rust-clippy/pull/17192)
- **Google Labs** · [Distinguish intentional omissions from missing design tokens](https://github.com/google-labs-code/design.md/pull/155) and [generate a `SITE.md` for Stitch](https://github.com/google-labs-code/stitch-skills/pull/91)
- **Craft** · [Crash-safe document replacement](https://github.com/storytold/craft-libs/pull/16) and [exact media timing and SMPTE timecode](https://github.com/storytold/craft-libs/pull/15)

## How I work

In [2023](https://github.com/zachshallbetter/Image-Inspector/commit/8e34590ff1596477eb2c23716686bfa4eb57d053), I started [Image Inspector](https://github.com/zachshallbetter/Image-Inspector) to check design files for spot colors, fonts, and layers before they reached a print-and-cut shop. With Adobe MCP, I’m on the other side of that handoff. The tool moving the artwork has to preserve the details the shop will check.

Take that red swatch. If I give an agent two images of the artwork and ask whether the transfer worked, it can compare the reds. To check whether the spot ink survived, it needs access to the swatch definitions in both documents.

<details>
<summary><strong>How I check a handoff</strong> · From intent to evidence</summary>

```mermaid
flowchart TD
    A["What did the person ask for?"] --> B["What must stay true?"]
    B --> C{"Is this action authorized?"}
    C -->|No| D["Stop and clarify"]
    D --> A
    C -->|Yes| E["Make the change"]
    E --> F["Inspect the result"]
    B --> G{"Does the evidence meet the requirement?"}
    F --> G
    G -->|No| H["Revise the work or the assumption"]
    H --> B
    G -->|Yes| I["Record what was verified"]
```

The [Intent and Evidence Project Engine](https://github.com/zachshallbetter/intent-evidence-project-engine) applies these checks to engineering work. It records what was requested, which work was authorized, what was checked, and what still blocks promotion.

</details>

## Studios and the shop floor

I co-founded [Cursed Crypt](https://zachshallbetter.com/work/cursed-crypt), where we made magnetic steel tiles for tabletop games. [755 backers pledged $99,004](https://www.backerkit.com/projects/cursedcrypt/mimics-grid) for Mimic’s Grid. I developed the write-on coating and set up the manufacturing workflow.

The steel could take the heat needed to cure the finish. The magnets couldn’t. [That decided the order of operations.](https://zachshallbetter.com/writing/the-material-is-the-contract)

I’ve taught web design and user experience, and I co-founded [Uxiliary](https://zachshallbetter.com/work/uxiliary), a design and engineering studio in Spokane. My work with other teams includes [SWAIA’s artist directory and marketplace](https://zachshallbetter.com/work/swaia), [video production prototypes](https://zachshallbetter.com/work/ai-video), and [front-end and CMS work for national campaigns](https://zachshallbetter.com/work/enterprise).

## Writing

<a href="https://judgmentmachines.com/"><img align="right" width="264" src="https://judgmentmachines.com/og/judgment-machines.png" alt="Judgment Machines — How we know enough to act."></a>

An agent has permission to draft an email. Can it send it? At [**Judgment Machines**](https://judgmentmachines.com/), I write about how we decide when we know enough to act. [Try the simulation](https://judgmentmachines.com/instruments/draft-to-send) to see what reaches the outbox when you change the permissions.

- [A Prototype Is Not a Proof](https://judgmentmachines.com/essays/a-prototype-is-not-a-proof) · What did the demo establish?
- [The Disappearing Apprenticeship](https://judgmentmachines.com/the-present-tense/the-disappearing-apprenticeship) · What could developers do once the assistant was gone?

<br clear="all">

### The Last Undo

<a href="https://judgmentmachines.com/books/the-last-undo"><img align="left" width="112" src="https://judgmentmachines.com/assets/the-last-undo-front.png" alt="The Last Undo by Zach Shallbetter"></a>

*What Must Be Established Before Consequence* · Manuscript in progress

How do you recognize the last moment a mistake is still cheap to reverse? In the sample, two pilots are about to take off. A few pages later, a bank examiner has to decide whether to pay for goods the bank will never see.

[Read the introduction](https://judgmentmachines.com/books/the-last-undo/read) · [25-page sample (PDF)](https://judgmentmachines.com/assets/the-last-undo-sample-r11b-cover-r6.pdf) · [About the book](https://judgmentmachines.com/books/the-last-undo)

<br clear="all">

### Selected essays

- **Design and materials** · [Why Interaction Became a Scientific Problem](https://zachshallbetter.com/writing/why-interaction-became-a-scientific-problem) · [The Material Is the Contract](https://zachshallbetter.com/writing/the-material-is-the-contract)
- **Evidence** · [Distance from Gray](https://zachshallbetter.com/writing/distance-from-gray) · [Seeded Recall](https://zachshallbetter.com/writing/seeded-recall)
- **Working with AI** · [Living Documentation](https://zachshallbetter.com/writing/living-documentation) · [The Prompt Was Never the Point](https://zachshallbetter.com/writing/behavioral-alignment-in-ai)

[All writing](https://zachshallbetter.com/writing) · [Judgment Machines essays](https://judgmentmachines.com/essays) · [Systems and principles](https://zachshallbetter.com/systems) · [Selected work](https://zachshallbetter.com/work)
