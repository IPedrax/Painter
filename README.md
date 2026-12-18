<div align="center">
  <img src="assets/icons/palette.svg" width="56" alt="" />
  <h1>Painter</h1>
  <p><strong>Generate and edit images with Nano Banana from inside Claude Code, on your own Google plan. Claude writes the prompt, the Antigravity CLI makes the picture, and there is no API key.</strong></p>
</div>

An image model follows a detailed prompt far better than a one-line wish, and writing that prompt is something Claude does well. The awkward part is reaching the model. As of December 2026, Google lists Nano Banana 3 on the Gemini API with no free tier, so calling it by key means a paid developer account on top of the plan you already have.

**Painter** uses the plan instead. The Antigravity CLI (`agy`) ships an `image-generator` subagent whose `generate_image` tool runs Nano Banana on your own Google account. Painter turns your idea into a full prompt, hands it to `agy` unchanged, looks at the result, saves it, and sends it to you in the chat.

Built and tested on **Linux with Claude Code**. It should work anywhere `agy` does, but I have not tried other platforms. No dependencies of its own: it is one `SKILL.md`, no scripts.

---

## <img src="assets/icons/sparkles.svg" width="20" align="absmiddle" alt="" /> What it does

- **Checks `agy` first.** Is it installed, is it signed in? If not, it asks you to fix that. It never signs in for you and never touches `agy`'s credential files.
- **Asks once.** Before the first image of a session it asks whether to generate with `agy`, unless your request already says so. After a yes it does not ask again.
- **Asks when the brief is thin.** "Make a logo" leaves too much to guess. If the subject, the use, the style or any exact text is missing, Painter asks up to four short questions in one message, each with a default you can accept, so "go with your defaults" is a full answer. A clear request gets no questions.
- **Writes the prompt.** Your request is a brief, not a prompt. Painter expands it into subject, setting, framing, light, style and palette, quotes any on-image text, and states what must stay out.
- **Passes it through unchanged.** A subagent handed only a bare brief writes its own prompt, so Painter always sends a finished one and tells the subagent to use it as written.
- **Checks the result.** It looks at the image against the brief and retries at most twice more if it clearly missed, because each run spends plan quota.
- **Saves and sends.** Every image goes into the skill's `images/` folder (or wherever you say) and is sent to you in the chat.
- **Edits.** Hand it an existing image and say what changes and what must stay identical.

---

## <img src="assets/icons/download.svg" width="20" align="absmiddle" alt="" /> Install

### <img src="assets/icons/terminal.svg" width="17" align="absmiddle" alt="" /> Claude Code (any platform)

```bash
claude plugin marketplace add IPedrax/Painter
```

```bash
claude plugin install painter@painter
```

### <img src="assets/icons/monitor.svg" width="17" align="absmiddle" alt="" /> As a plain skill

```bash
git clone https://github.com/IPedrax/Painter.git && cp -r Painter/skills/Painter ~/.claude/skills/
```

> **Restart Claude Code after installing**, then `/Painter` is available and the skill triggers on requests to generate or edit an image.

> **Where images go.** The default is the skill's own `images/` folder. A plugin update replaces that folder, so with the marketplace install either move the keepers out, name another folder when you ask, or use the plain-skill install, where `images/` stays put.

### Requirements

- The **Antigravity CLI (`agy`)**, installed and signed in. Get it from [antigravity.google](https://antigravity.google/), then run `agy login` in your own terminal.
- A Google account Antigravity accepts. If login stops with "Account verification is required", that is Google's check on the personal plan: verify the account or use another personal one.

---

## <img src="assets/icons/chat.svg" width="20" align="absmiddle" alt="" /> How to use it

Ask in plain words. A tool name is optional. If the request is thin, Painter asks a few quick questions first, each with a default you can accept.

> make me an app icon for a budgeting app, flat, teal, square

> generate a 16:9 banner of a rainy neon street with the word "OPEN" lit in a shop window

> edit this photo, change only the jacket to navy, keep everything else identical: ./me.jpg

Or call it directly: `/Painter a lighthouse at dusk, oil painting, 3:4`.

Allowed aspect ratios: 1:1, 2:3, 3:2, 3:4, 4:3, 9:16, 16:9.

---

## <img src="assets/icons/settings.svg" width="20" align="absmiddle" alt="" /> How it works

1. **Preflight.** `agy login --status` once per session.
2. **Confirm.** One line asking to use `agy`, skipped if you already named it.
3. **Ask.** If the brief is too thin (no clear subject, use, style or exact text), a few short questions in one message, each with a default you can accept.
4. **Prompt.** Claude writes a 60 to 150 word prompt and picks the aspect ratio for the use.
5. **Generate.** One headless call, with the prompt in a quoted heredoc so quotes and `$` survive:

   ```bash
   agy --print-timeout 4m --print "$(cat <<'EOF'
   Use the image-generator subagent. Have it call generate_image exactly once and pass the Prompt below verbatim ...
   Prompt:
   <the prompt>
   EOF
   )"
   ```

6. **Check, save, send.** `agy` replies with a path under `~/.gemini/antigravity-cli/brain/`. Painter copies the file into `images/`, reads it against your brief, and sends it to the chat.

Your prompt, and any reference image you pass, is sent to Google through `agy`. Painter asks before sending anything that looks private.

---

## <img src="assets/icons/layers.svg" width="20" align="absmiddle" alt="" /> Example

<div align="center">
  <img src="assets/examples/teal_paper_boat.jpg" width="320" alt="A flat teal origami paper boat on a wavy blue line, plain white background" />
</div>

The prompt, sent through Painter's template:

> A minimalist flat icon of a teal origami paper boat floating on a single wavy line of water, viewed from the side, solid plain white background, no shadow, no border, crisp edges.

---

## <img src="assets/icons/check.svg" width="20" align="absmiddle" alt="" /> What the testing found

Small sample, one machine, so read these as observations and not as measurements.

- **The prompt arrived unchanged.** In two runs, one with the "verbatim" instruction and one without, the prompt recorded in the `generate_image` call matched the one sent, character for character. When I handed the subagent only a one-line brief, it wrote a longer prompt of its own. What Google's server does after the tool call is not visible from here.
- **Output.** Both images came back as 1024x1024 JPEGs. You cannot choose the model, the resolution or transparency.
- **One account failed, another worked.** On one Google account, every image call returned HTTP 500 "Internal error encountered" while chat worked, in both the CLI and the IDE. After switching accounts, the first image generated. Painter stops after a repeated 500 and suggests switching accounts, rather than retrying.
- **A named copyrighted character returned no image.** A prompt that named a comic character failed twice with "no image generated in response", about 15 seconds each time and with no server error. The same scene with an original character generated on the first try. That fits a copyright or content decline, but the CLI never says why, so it is one prompt and not a confirmed rule. Painter stops after that error and offers an original design instead of rewording around it.
- **The question step.** Checked with three simulated requests, each run by a small model reading `SKILL.md` with no `agy` call. "Make me a logo" got four short questions with defaults. A fully specified banner request got none, only a one-line note of the defaults chosen. "Make my profile photo look better" got a which-photo question and a consent question before uploading. Not yet seen in a live session.
- **Not tested.** Reference-image edits, and the "agy not installed" and "signed out" paths on a clean machine. They are written from what the CLI printed, not from a clean-room run.

---

## <img src="assets/icons/check.svg" width="20" align="absmiddle" alt="" /> Verify

```bash
agy login --status
```

```bash
claude plugin validate .
```

Then ask Claude Code for a test image and watch for the one-line `agy` question.

---

## <img src="assets/icons/file.svg" width="20" align="absmiddle" alt="" /> A note on what this is for

Painter is an unofficial wrapper. It is not made by or affiliated with Google. It drives the `agy` CLI, whose image subagent is undocumented and can change without notice, so a future `agy` release may break it. Every image uses your own plan's quota and falls under your Google terms.

It is for single images and small sets. It does not do vector or SVG art, transparent PNGs on demand, or bulk generation.

---

## <img src="assets/icons/file.svg" width="20" align="absmiddle" alt="" /> License

Painter is [MIT](LICENSE).
