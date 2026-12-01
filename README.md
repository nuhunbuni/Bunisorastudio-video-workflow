# bunisorastudio-video-workflow

Make AI fashion editorial video the Bunisora Studio way: character sheet first, then storyboard, then break the action into timed beats, then generate clip by clip in Google Flow with a fisheye + dynamic camera look, and stitch the renders as they come out.

Source: [@ditostudio_ on Threads, 30 Nov 2026](https://www.threads.com/@ditostudio_/post/DgXZ-9eE5jv) — an AI fashion editorial (not a real brand shoot) selling an oversized hoodie: fisheye lens + dynamic camera + urban streetwear.

## The workflow

1. **Character sheet** — front / side / back / 3-4 views + 3 expression close-ups, locked 9:16, plain background, no text. Wardrobe wording written once, reused verbatim everywhere.
2. **Master Character Product** — for affiliate / UMKM video, lock the product the same way: shape, colour, texture, material, logo and text, reused verbatim. AI changes the scene, not the product. Start from a single real product photo when there is no shoot.
3. **Storyboard** — one row per shot: beat, emotion, action, camera, location, props.
4. **Penggal aksi (break down the action)** — timed beats per shot (0–2s, 2–5s…), one main motion per beat, checked against real life.
5. **Generate in Flow** — story order, 1 clip at a time, max 10s per clip. Observed settings: Omni 1.1 Flash, 9:16, 720p, x1, 10s, 15 AI points per generate, reference images from the gallery. Confirm cost on your own account first.
6. **Stitch as-is** — renders used exactly as generated, joined in free CapCut. No regrade, no re-edit unless asked.

## The camera formula

- Fisheye / ultra-wide, pronounced barrel distortion, circular vignette
- Low angle, dynamic tracking / fast dolly-in, handheld feel, one movement per clip
- Urban streetwear editorial: graffiti alley, overcast cinematic light, energetic walk + pose
- Structured drone flyover when the scene needs it: route as a chain of places, then altitude (Low / Medium / High), then flight speed (Slow / Medium / Fast). Default: Medium altitude, Slow speed, one drone move per clip.

## Install

Copy this folder into your agent's skills directory:

- **Muse:** `~/workspace/custom-skills/bunisorastudio_video_workflow/`
- **Claude Code / agent skills:** `.claude/skills/bunisorastudio-video-workflow/`

Then tell your agent to read `SKILL.md` first before any new AI video project. It delegates six-part cinematic prompts, Creative Pack, continuity, stitching and frame verification to your existing video skill (`muse_video_hybrid` in our setup).

## Notes

- The Meta AI reply under the original post is **not** the author's prompt — it describes a male model in a black hoodie, while the video shows a woman in a brown hoodie. Treat it as an unverified recreation.
- Flow model availability, pricing and region support vary by account. This skill never promises a generate will run on yours.

## License

MIT — see [LICENSE](LICENSE).
