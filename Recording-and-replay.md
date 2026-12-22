## Record a flight

1. Connect to the game, press **D** and check that **Fresh frames** increases.
2. Choose **Start recording**. Look for the red **REC** timer. Keep the launcher open. The recorder works independently of the dashboard tab.
3. Try a short route such as New Babbage to Port Tressler. Let alignment and quantum travel complete, deploy gear and wait a few seconds after touchdown.
4. Select **REC** or press **D**, then choose **Stop & save**. Confirm the duration and frame count under **Saved flights**.

## Replay a session

Choose a saved session or use **Open file** for an existing `.ndjson` flight. **Disconnect & replay** ends the current live connection. Pause, drag the timeline or select a speed from **0.5× to 8×**. **Jump to event** pauses at a sample so you can inspect an approach, touchdown or stream interruption. **Exit replay** returns to the atlas. Reconnect to see live data again.

The player rebuilds views and events from samples, so you can inspect a flight with different pins. Camera movements and previous layout choices stay separate. Altitude callouts stay silent during replay. The recorder saves telemetry samples.

## Review a flight

Open **Diagnostics → Flight debrief**. A live session summarizes its observed samples. A replay covers the whole recording. The panel shows airborne time, quantum travel, combat, fuel, landings and any driving, mining or salvage time observed. Shield and health totals count drops in percentage points, including losses after repairs or recharges. Gaps over one second are excluded.

![Flight debrief with fuel use, combat losses, peak load and touchdown speed](https://raw.githubusercontent.com/ianarsenault-tn/Starlemetry/v0.1.0-beta.3.preview.5/docs/screenshots/debrief.jpg)

## Limits and recovery

Recording ends at the first of **180,000 fresh frames**, approximately **128 MiB** or **four hours**. At 20 Hz the frame limit is about 2½ hours. Detailed samples can reach the size limit sooner. Start a new recording to continue.

If a session closes unexpectedly, use **Open file** on a copy of the partial file. A recording with valid complete samples can play through the last readable sample. Keep the original file intact while investigating. Check [[Privacy and storage]] before sharing anything.
