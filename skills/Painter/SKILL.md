---
name: Painter
description: Painter generates or edits images with Google's Nano Banana through the user's Antigravity CLI (`agy`), using their own Google plan instead of an API key. Use this whenever the user asks to generate, make, create, draw, design or edit an image, picture, illustration, icon, logo, texture, poster, thumbnail, mockup or concept art, or mentions Painter, Nano Banana, Gemini image generation, Antigravity or agy image generation, even if they name no tool. agy is the only generator this skill uses. It checks that agy is installed and signed in, confirms the user wants agy, writes the prompt (Claude's prompt is the point), runs agy headless, looks at the result, saves it in the skill's images folder and sends it in the chat. Not for vector or SVG art, and not for pixel-art scenes built with the pixelcore skill.
---

# Painter

Painter makes images with Nano Banana through `agy`, the Antigravity CLI. `agy` has a built-in `image-generator` subagent. Its `generate_image` tool runs Nano Banana on the user's own plan. This skill writes the prompt, hands it to agy unchanged, checks the picture, saves it and sends it to the user. There is no API key, no paid API tier and no browser.

## 1. Preflight (once per session, before the first image)

```bash
command -v agy; agy login --status
```

- **agy not found.** Tell the user and ask how they want to install it (on many setups it lives at `~/.local/bin/agy`). Install nothing without a yes. If `login --status` is an unknown command, the build is old: `agy update`.
- **"not signed in".** Ask the user to run `agy login` in their own terminal and tell you when it's done. It is a browser sign-in, so never do it for them and never read or move agy's credential files. If login stops with "Account verification is required", that is Google's check on the personal plan: the user has to verify that account or use another personal Google account.
- **"Signed in as ...".** Good. The line contains the user's email. Don't repeat it unless they ask.

Check again only if a later agy call says to sign in.

## 2. Confirm the generator

agy is the only generator here, and every image draws on the user's plan quota. If the request already names agy, Antigravity, Painter or Nano Banana, or the user has said to default to agy, go ahead. Otherwise ask once, in one line, before the first image: "Generate this with agy (Nano Banana on your Antigravity plan)?" Once they agree, don't ask again that session. If they decline, stop and say this skill has no other backend.

## 3. Write the prompt

The user's request is a brief, not the prompt. Turn it into a short paragraph a photographer or illustrator could act on:

- Subject and action, setting, composition and framing, lighting, medium or style, palette. Concrete visual nouns steer an image model better than adjectives like "beautiful".
- Exact on-image text goes in quotes, with where it sits and the lettering style. Keep it short, because long text is where spelling breaks.
- State must-avoid details as plain constraints ("solid off-white background, no shadow, no border"). A bare mention of a thing invites the model to draw it.
- To edit an existing image, pass it through `ImagePaths` and say what changes and what must stay identical ("change only the jacket to navy; keep face, pose and background unchanged").
- Choose the aspect ratio for the use: `1:1` icons, `16:9` banners, `9:16` phone screens. Allowed: 1:1, 2:3, 3:2, 3:4, 4:3, 9:16, 16:9.
- 60 to 150 words is plenty. Don't pad.

Reference images are uploaded to Google. Confirm with the user before sending anything that looks private.

## 4. Generate

Run from the user's project folder, because agy treats the current directory as its workspace. Give Bash a timeout of at least 300000 ms. Don't add `--dangerously-skip-permissions`, it isn't needed.

```bash
agy --print-timeout 4m --print "$(cat <<'EOF'
Use the image-generator subagent. Have it call generate_image exactly once and pass the Prompt below verbatim: no rewriting, no additions, no cuts. ImageName: <short_snake_case_name>. AspectRatio: <ratio>. ImagePaths: <absolute paths, or drop this line>.
If generate_image fails, do not retry and do not change the prompt. Reply with the exact error. Otherwise reply with only the absolute path of the saved image.

Prompt:
<the prompt>
EOF
)"
```

The quoted heredoc keeps quotes, `$` and backticks in the prompt intact. The "verbatim" line is there because the subagent otherwise rewrites the brief into its own prompt. In a test the recorded `generate_image` prompt matched the one sent, character for character, but a model still sits between you and the image tool, so that is not a guarantee. One run makes one image. For variations, change the prompt and run again, and tell the user how many runs that is first.

## 5. Check, save, send

1. The reply is a path like `~/.gemini/antigravity-cli/brain/<conversation>/<ImageName>_<timestamp>.jpg`. If it has no path, find the newest file: `ls -t ~/.gemini/antigravity-cli/brain/*/*.jpg ~/.gemini/antigravity-cli/brain/*/*.png 2>/dev/null | head -3`.
2. Save every generated image in this skill's `images/` folder, the one next to this SKILL.md (the skill's base directory is shown when it loads), unless the user asked for another place. Keep the filename agy gave it. It ends in a timestamp, so nothing gets overwritten. Do this for retries too.
   ```bash
   mkdir -p "<skill base dir>/images" && cp "<path from agy>" "<skill base dir>/images/"
   ```
3. Read the saved image and compare it with the brief. If it clearly misses (wrong subject, garbled text, wrong style), fix the prompt and regenerate, at most twice more, because each run spends quota.
4. Always send the image into the chat, without being asked. Use SendUserFile with display `render` when that tool exists. If it doesn't, the Read in step 3 already shows it. If you regenerated after a miss, send the final image and say the earlier ones are in `images/`. End with the saved path on one line.

## What agy can't do

There is no choice of model, resolution or transparency. The server picks the model, and the images seen so far were 1024x1024 JPEGs. If the user needs a transparent PNG, say so. A solid plain background makes a cut-out easy later.

## When it fails

- **"Please sign in".** Back to step 1.
- **HTTP 500 "Internal error encountered" on every image while chat works.** Seen once, on one account, where a different account worked at once. Treat repeated 500s as an account or plan problem, not a prompt problem. Don't loop. Tell the user, and suggest `agy logout` then `agy login` with another account.
- **429 or quota errors.** The plan's limit is reached. Say so and stop.
