# ComfyUI-LoadAudioandSplit

A ComfyUI custom node for splitting audio based on frame counts — useful for syncing audio chunks to video generation workflows.

Splits an audio input into multiple segments where each segment's duration is calculated from connected frame counts and FPS.

**Duration = frames / fps**

### Features

- Auto-detects connected frame inputs (no manual scene count needed)
- Outputs up to 50 audio segments
- Handles missing audio gracefully with silence fallback
- Stereo output (mono inputs are converted automatically)

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| audio | AUDIO | Source audio to split |
| fps | FLOAT | Frames per second (default: 25) |
| frames_1 - frames_50 | INT | Frame count for each segment (connect as needed) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| scene_count | INT | Number of detected segments |
| total_duration | FLOAT | Total audio duration in seconds |
| audio_1 - audio_50 | AUDIO | Split audio segments |

## Installation

Clone into your `ComfyUI/custom_nodes/` folder:

```
cd ComfyUI/custom_nodes
git clone https://github.com/ckinpdx/ComfyUI-LoadAudioandSplit
```

Restart ComfyUI.

## Usage

1. Connect your audio source
2. Set your FPS (default 25)
3. Connect frame counts to `frames_1`, `frames_2`, etc.
4. Node auto-detects connections and outputs matching audio chunks

**Duration = frames / fps**
