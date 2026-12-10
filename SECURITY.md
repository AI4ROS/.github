# Security Policy

## Supported versions

AI4ROS projects are developed on their default branch (`main`) and published as tagged releases. Security fixes are applied to the latest release line of each project. Older releases may not receive fixes, so please reproduce the issue with the latest release before reporting it.

| Project                                                | Supported                 |
| :----------------------------------------------------- | :------------------------ |
| [yolo_ros](https://github.com/AI4ROS/yolo_ros)         | Latest release and `main` |
| [llama_ros](https://github.com/AI4ROS/llama_ros)       | Latest release and `main` |
| [whisper_ros](https://github.com/AI4ROS/whisper_ros)   | Latest release and `main` |
| [audio_common](https://github.com/AI4ROS/audio_common) | Latest release and `main` |
| [piper_ros](https://github.com/AI4ROS/piper_ros)       | Latest release and `main` |
| [chatbot_ros](https://github.com/AI4ROS/chatbot_ros)   | Latest release and `main` |

A repository may publish its own `SECURITY.md`; when it does, that policy takes precedence for that repository.

## Reporting a vulnerability

**Please do not open a public issue for a security vulnerability.**

Use GitHub's private vulnerability reporting in the affected repository:

1. Open the repository on GitHub.
2. Select the **Security** tab.
3. Select **Report a vulnerability**.
4. Describe the issue and submit the report.

If private vulnerability reporting is not available, email **mgons@unileon.es** with the subject `[SECURITY] <project>`. Do not include passwords, private keys or personal data; we can arrange a safer channel if needed.

Include as much of the following as you can:

- Affected project, package, version or commit.
- ROS 2 distribution and installation method.
- A description of the vulnerability and its impact.
- Reproduction steps or a proof of concept.
- Any known mitigations or a suggested fix.
- How you would like to be credited, or whether you prefer to remain anonymous.

## What to expect

We will acknowledge the report, investigate it and keep you informed of the progress. When a fix is ready, we will coordinate disclosure with you and publish an advisory where appropriate. We are happy to credit reporters unless they prefer to remain anonymous.

AI4ROS is a community project maintained on a best-effort basis, so response times may vary. Please do not disclose the issue publicly until a fix or mitigation is available.

## Scope

This policy covers vulnerabilities in AI4ROS source code and in the way our packages integrate their dependencies.

Third-party projects and model weights should be reported to their upstream maintainers. This includes, among others, [llama.cpp](https://github.com/ggerganov/llama.cpp), [whisper.cpp](https://github.com/ggerganov/whisper.cpp), [ONNX Runtime](https://github.com/microsoft/onnxruntime), [Ultralytics](https://github.com/ultralytics/ultralytics), [Piper](https://github.com/OHF-Voice/piper1-gpl), [PortAudio](https://www.portaudio.com/) and the [ROS 2](https://ros.org/) ecosystem. If the problem is in how AI4ROS uses an upstream component, report it to us and we will coordinate with the upstream project.

## Safe harbor

We welcome good-faith security research. We will not pursue legal action for research that respects this policy, avoids privacy violations, avoids disrupting services and does not access data that the researcher does not own or have permission to test.
