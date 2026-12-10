<div align="center">

<img src="../images/AI4ROS_Robotics_Logo.png" alt="AI4ROS logo"/>

# AI4ROS

**Modern AI for ROS 2 robots — perception, speech, language and conversation, on-device and in C++.**

[![ROS 2](https://img.shields.io/badge/ROS%202-native-22314E?style=flat-square&logo=ros&logoColor=white)](https://ros.org)
[![C++](https://img.shields.io/badge/C%2B%2B-native-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://isocpp.org)
[![On-device](https://img.shields.io/badge/inference-on--device-2ea44f?style=flat-square)](https://github.com/AI4ROS)
[![License](https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-blue?style=flat-square)](https://github.com/AI4ROS)

</div>

AI4ROS (**AI for ROS**) builds open-source ROS 2 packages that put state-of-the-art artificial intelligence on real robots. We wrap leading open models — Ultralytics YOLO, llama.cpp, whisper.cpp, Silero VAD and Piper — in native C++ ROS 2 nodes with standard topics, actions, services and parameters.

The result is a practical AI stack for robotics: a robot can **see**, **hear**, **understand**, **reason** and **talk**, with no cloud dependency at runtime and a native C++ core.

---

## The stack

The projects are independent building blocks that compose over standard ROS 2 interfaces. The voice assistant is self-contained; vision plugs into your robot application through regular topics.

```mermaid
flowchart LR
    subgraph Vision["Vision"]
        CAM([Camera]) -->|frames| YOLO["yolo_ros<br/>detection · segmentation<br/>pose · tracking · 3D"]
        YOLO -->|detections · tracks · 3D| TOPICS([ROS 2 topics])
    end

    subgraph Voice["Voice assistant"]
        MIC([Microphone]) -->|audio| AUDIO["audio_common<br/>capture · playback · AEC"]
        AUDIO -->|audio| WHISPER["whisper_ros<br/>VAD + speech-to-text"]
        WHISPER -->|transcript| CHAT["chatbot_ros<br/>dialogue + memory"]
        CHAT -->|prompt| LLAMA["llama_ros<br/>LLM / VLM"]
        LLAMA -->|response| CHAT
        CHAT -->|text| PIPER["piper_ros<br/>text-to-speech"]
        PIPER -->|audio| AUDIO
        AUDIO -->|audio| SPK([Speaker])
    end
```

`yolo_ros` is **not** a dependency of `chatbot_ros` or `llama_ros`: it publishes detections, tracks and 3D objects on standard topics for your application to consume. `llama_ros` can also receive images directly for VLM prompts, without going through YOLO.

- **See** with [`yolo_ros`](https://github.com/AI4ROS/yolo_ros): detection, segmentation, pose, oriented boxes, classification, tracking and 3D lifting.
- **Hear** with [`audio_common`](https://github.com/AI4ROS/audio_common) and [`whisper_ros`](https://github.com/AI4ROS/whisper_ros): PortAudio capture, echo cancellation, VAD and speech-to-text.
- **Think** with [`llama_ros`](https://github.com/AI4ROS/llama_ros): local LLMs and VLMs, tool calling, reasoning, embeddings and reranking.
- **Speak** with [`piper_ros`](https://github.com/AI4ROS/piper_ros): neural text-to-speech with downloadable voices.
- **Converse** with [`chatbot_ros`](https://github.com/AI4ROS/chatbot_ros): a complete voice assistant with barge-in and memory.

## Projects

| Project                                                    | What it does                                                                                                                                                                                                                               |                                                       Docs                                                        |  License   |
| :--------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------: | :--------: |
| [**yolo_ros**](https://github.com/AI4ROS/yolo_ros)         | Ultralytics YOLO for ROS 2: object detection, instance segmentation, human pose, OBB, classification, ByteTrack/BoT-SORT tracking and 3D detection from depth. Pure C++/ONNX Runtime with CUDA, TensorRT, QNN and CPU execution providers. |  [README](https://github.com/AI4ROS/yolo_ros#readme) · [docs](https://github.com/AI4ROS/yolo_ros/tree/main/docs)  |    MIT     |
| [**llama_ros**](https://github.com/AI4ROS/llama_ros)       | llama.cpp for ROS 2: GGUF LLMs and VLMs, OpenAI-compatible chat completions, tool calling, reasoning, streaming, embeddings, reranking, speculative decoding, GBNF grammars and LoRA.                                                      | [README](https://github.com/AI4ROS/llama_ros#readme) · [docs](https://github.com/AI4ROS/llama_ros/tree/main/docs) |    MIT     |
| [**whisper_ros**](https://github.com/AI4ROS/whisper_ros)   | Silero VAD + whisper.cpp speech-to-text for ROS 2, with streaming transcription, language detection and translation, token timestamps and speaker turns.                                                                                   |                              [README](https://github.com/AI4ROS/whisper_ros#readme)                               |    MIT     |
| [**audio_common**](https://github.com/AI4ROS/audio_common) | PortAudio-based audio capture and playback for ROS 2, with espeak TTS, a WAV music player and WebRTC acoustic echo cancellation so a robot can keep listening while it speaks.                                                             |                              [README](https://github.com/AI4ROS/audio_common#readme)                              |    MIT     |
| [**piper_ros**](https://github.com/AI4ROS/piper_ros)       | Piper neural text-to-speech for ROS 2, with Hugging Face voice downloads, multi-speaker voices and English/Spanish launch examples.                                                                                                        |                               [README](https://github.com/AI4ROS/piper_ros#readme)                                |    MIT     |
| [**chatbot_ros**](https://github.com/AI4ROS/chatbot_ros)   | A complete voice assistant for ROS 2, orchestrating Whisper, llama_ros, Piper and AEC with a YASMIN state machine. Barge-in, short- and long-term memory, voice-friendly answers.                                                          |                              [README](https://github.com/AI4ROS/chatbot_ros#readme)                               | Apache-2.0 |

> **Model licenses are separate.** The repositories are open source, but model weights keep their upstream licenses. For example, Ultralytics YOLO weights are AGPL-3.0 unless you have a commercial license from Ultralytics. Always check the license of the model you deploy.

## Quick start

All projects are standard ROS 2 `colcon` packages. You need a working ROS 2 installation, `rosdep` and (where noted) `vcstool`.

### See: object detection with YOLO

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/AI4ROS/yolo_ros.git
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
# expects /camera/rgb/image_raw and /camera/depth/image_raw — edit config/yolo.yaml for your camera
ros2 launch yolo_bringup yolo.launch.py
```

### Think: run a local LLM

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/AI4ROS/llama_ros.git
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install   # add -DGGML_CUDA=ON for CUDA
source install/setup.bash
ros2 llama launch $(ros2 pkg prefix llama_bringup)/share/llama_bringup/models/Llama-3.yaml
ros2 llama prompt "Do you know ROS 2?" -t 0.0
```

### Converse: launch the full voice assistant

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/AI4ROS/chatbot_ros.git
vcs import < chatbot_ros/dependencies.repos
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build   # add --cmake-args -DGGML_CUDA=ON for CUDA
source install/setup.bash
ros2 launch chatbot_bringup chatbot.launch.py
```

Each repository README covers the installation options it supports: CPU, CUDA, TensorRT, QNN, multi-camera pipelines (YOLO) and Docker.

## Why AI4ROS

- **C++ first.** The inference and ROS 2 node implementations are native C++. Python is used for launch files, demos and optional tooling — not for inference.
- **On-device by default.** GGUF and ONNX models run locally. No API keys, no cloud round-trips, no data leaving the robot.
- **Bring your own model.** Any compatible GGUF or ONNX checkpoint; no vendor lock-in.
- **Accelerator-ready.** CPU, CUDA, TensorRT, OpenVINO, Qualcomm Hexagon NPU; x86_64 and aarch64.
- **Native ROS 2.** Standard messages, actions, services, parameters, lifecycle nodes and composable plugins.
- **Built to be tested.** CI build matrices across ROS 2 distributions, plus Docker images for reproducible setups.

## Documentation and support

- [Contributing guide](https://github.com/AI4ROS/.github/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/AI4ROS/.github/blob/main/CODE_OF_CONDUCT.md)
- [Security policy](https://github.com/AI4ROS/.github/blob/main/SECURITY.md)
- [Support](https://github.com/AI4ROS/.github/blob/main/SUPPORT.md)

If you use AI4ROS in academic work, cite the repository you use — citation metadata is in each project's `CITATION.cff`.

## Built on

AI4ROS stands on the work of [llama.cpp](https://github.com/ggerganov/llama.cpp), [whisper.cpp](https://github.com/ggerganov/whisper.cpp), [Ultralytics](https://github.com/ultralytics/ultralytics), [Piper](https://github.com/OHF-Voice/piper1-gpl), [Silero VAD](https://github.com/snakers4/silero-vad), [PortAudio](https://www.portaudio.com/), [ONNX Runtime](https://onnxruntime.ai/) and the [ROS 2](https://ros.org/) ecosystem.

---

<div align="center">

**AI4ROS — AI for ROS 2.**

Maintained by [Miguel Á. González-Santamarta](https://github.com/mgonzs13) and contributors.

</div>
