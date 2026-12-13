# AT-7.3 — In-car three-stop drive to the deployed cloud

Real drive of the edge app. There is no harness script.

Spec: [test.md](../../../../project_management/specs/test.md) § AT-7.3.

## Run (in the car)

Pi, camera, Coral, and buzzer installed, and the buzzer produces the coded
pulses. `src/main/edge/.env` points at Render. AWS, Supabase, and the Render
backend are deployed and configured. Deployed-cloud integration has passed.
The production site has Try it out detailed playback. `record_safe_events` is
on, so a complete stop is clipped too.

```bash
sudo systemctl start netrapi-edge
journalctl -u netrapi-edge -f
```

Boot health checks must pass. Then drive to three stop signs: a complete stop,
a rolling stop, and a run-through. The live app records and uploads each clip.
Stop capture with `sudo systemctl stop netrapi-edge` when the drive is done.

`python main.py` from `src/main/edge` is the same app without systemd.

## Verify

Inspect the three new clips in Pi SQLite (`src/main/db/netrapi.db`), Supabase,
and AWS. Each row has `s3_stored` true and an `s3_key`. Open each object in
the AWS console, and confirm the clip number and that the footage matches the
stop that was driven.

`at_7_3_evidence.txt` is that note. It covers both of these:

- Whether the coded beeps worked (1 complete / 2 rolling / 3 run-through). The drive video does not need audio.
- That all three rows exist in SQLite and Supabase with `s3_stored` true and the `s3_key` of the objects opened in AWS, and that each object's clip number and footage match the stop that was driven.

On https://netrapi.vercel.app, open each clip in Try it out detailed playback
and confirm the animation plays with the video. Tag the clips `real_world`
and set `public_visible` so the list includes them.
