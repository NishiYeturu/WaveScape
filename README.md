# WaveScape

WaveScape is a wearable prototype that uses vibration to tell blind, deaf, and deafblind users where a potential hazard is coming from. A Raspberry Pi 5 processes camera and microphone data and drives the haptic motors.

For example, when the camera detects a nearby vehicle on the left, the fast alert path can cue the wearer on that side while the system builds a more detailed picture of the scene.

## How it works

1. **Sense.** [Vision and audio processing](process/) detect objects, estimate distance, and identify the direction of sounds.
2. **Prioritize.** The [router](fusion/router.py) can send an urgent alert from object and proximity data without waiting for the language model.
3. **Track.** The [scene mapper](fusion/spatial_mapper.py) uses Gemma to interpret the surroundings. The [predictor](fusion/predictor.py) estimates motion between updates.
4. **Alert.** The [haptic controller](output/haptic.py) turns direction and urgency into motor patterns. The [dashboard](ui/) shows the detections and alerts for debugging.

## Explore the project

| Start here | What to look for |
| --- | --- |
| [Main pipeline](main.py) | Sensor inputs, mock mode, and hardware options |
| [System notes](project.md) | Hardware layout, model setup, and example commands |
| [Performance notes](PERF.md) | Experiments on the Raspberry Pi and their tradeoffs |
| [Training utilities](finetune/) | Scripts for generating model training data |
| [Pipeline tests](tests/test_pipeline.py) | Routing, parsing, and tracking checks that use a running model server |

The team used **ThreatDetect** as a working name in the engineering notes. The software supports local inference and optional offloading to a second computer. Set `LLAMA_URL` and `MAC_HOST` for your own environment if you use external inference. This copy defaults to local addresses. Model weights and device calibration files are separate.

This is a research prototype. It has not been validated as a mobility aid.

## Credits

WaveScape was a five-person team project for the Google Gemma 4 Hackathon. This is Nishi Yeturu’s portfolio copy of the [team repository maintained by Ishaan Gubbala](https://github.com/IshaanGubbala/WaveScape). The original code commits are credited to IshaanGubbala. This copy removes device access details and replaces machine-specific paths with portable defaults.

### Project history

The files above are a snapshot. The [Git history archive](history/WaveScape.bundle) contains all 46 original code commits with the team’s device details removed, plus this portfolio’s introduction. The cleanup changes commit IDs. Author names, dates, and commit messages are preserved.

To explore the history, clone the bundle from the root of this repository after downloading the files.

~~~sh
git clone -b main history/WaveScape.bundle WaveScape-history
git -C WaveScape-history log --oneline
~~~
