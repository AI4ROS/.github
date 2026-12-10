# Contributing to AI4ROS

Thanks for your interest in AI4ROS! We build open-source AI for ROS 2, and contributions of every kind are welcome: bug reports, feature requests, documentation, examples, model support and code.

This guide applies to every repository in the [AI4ROS organization](https://github.com/AI4ROS). A repository may include its own `CONTRIBUTING.md` with project-specific rules; when it does, that file takes precedence.

By participating in an AI4ROS project, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report a bug** — open an issue with the bug report form.
- **Request a feature** — open an issue with the feature request form.
- **Improve documentation** — fix typos, clarify installation steps, add examples.
- **Contribute code** — fix a bug, add a model backend, improve performance.
- **Share a demo** — show what you built; examples help everyone.
- **Review** — review pull requests and help answer questions.

## Before you start

1. Search the repository's existing issues and pull requests. Your question may already be answered.
2. Read the repository `README.md`, the `docs/` folder and the relevant launch and parameter files.
3. For a large change, open an issue first to discuss the design. This avoids wasted work and keeps the change aligned with the project's direction.
4. For a security issue, follow [SECURITY.md](SECURITY.md). Never report vulnerabilities in a public issue.

## Reporting bugs

Open an issue in the affected repository and use the **Bug report** form. A good report includes:

- **Project and package** — for example, `yolo_ros` / `yolo_ros`.
- **Version** — the release tag or the commit SHA (`git rev-parse HEAD`).
- **ROS 2 distribution** and how you installed it (source, Docker, binary packages).
- **Platform** — OS, architecture, GPU, driver, CUDA/cuDNN/TensorRT version, ONNX Runtime or llama.cpp/whisper.cpp version.
- **Model** — name, format, export command and source. Do not upload proprietary weights.
- **Steps to reproduce** — the smallest sequence that triggers the problem.
- **Expected and actual behavior**.
- **Logs** — the full error, preferably with `--ros-args --log-level debug`. Use a paste service for long logs.

Remove secrets, API keys and private data before posting.

## Requesting features

Open an issue with the **Feature request** form. Describe:

- The problem or use case, not only the proposed solution.
- Who benefits and how the feature fits the ROS 2 ecosystem.
- Alternatives or workarounds you have considered.
- Whether you are willing to contribute the implementation.

## Development setup

You need a working ROS 2 installation, plus `colcon`, `rosdep`, `vcstool` and Git. See each repository README for the supported ROS 2 distributions.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/AI4ROS/chatbot_ros.git   # replace with the repository you are working on
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Some repositories need additional sources:

```bash
cd ~/ros2_ws/src
vcs import < chatbot_ros/dependencies.repos   # example; use the repository's dependencies.repos
```

Build flags used by the projects include:

- `-DGGML_CUDA=ON` — CUDA for llama.cpp and whisper.cpp based packages.
- `-DONNX_GPU=ON` — CUDA/TensorRT for the ONNX Runtime based YOLO packages.
- `-DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS` — CPU acceleration for whisper.cpp.

Run the tests before opening a pull request:

```bash
colcon test
colcon test-result --verbose
```

Use `--packages-select <package>` to iterate on a single package.

## Code style

- **C++** — follow the repository `.clang-format`; run `clang-format -i` on the files you change. Target C++17 unless the package states otherwise.
- **Python** — follow the formatter configured by the repository (Black or Ruff). If a `.pre-commit-config.yaml` exists, run `pre-commit run --all-files`.
- **ROS 2** — follow the [ROS 2 developer guide](https://docs.ros.org/en/rolling/Contributing/Developer-Guide.html) and the [code style guidelines](https://docs.ros.org/en/rolling/Contributing/Code-Style-Language-Versions.html).
- **Documentation** — update the README, `docs/` and parameter tables when behavior changes.
- **Generated files** — do not commit build artifacts, model weights or large binaries.

## Pull requests

1. Fork the repository and create a branch from the default branch.
2. Use a descriptive branch name, for example `fix/empty-depth-frame`, `feat/qnn-provider` or `docs/cuda-install`.
3. Keep the change focused: one logical change per pull request.
4. Add or update tests and documentation.
5. Make sure the CI checks pass and the tests pass locally.
6. Fill in the pull request template: summary, related issue, type of change, testing and checklist.
7. Link the issue with `Closes #123` when the pull request resolves it.
8. Be responsive to review comments; maintainers may ask for changes before merging.

Use clear, imperative commit messages:

```text
fix: handle empty depth frames in 3D lifting
feat: add QNN execution provider
docs: clarify the TensorRT engine cache
```

Maintainers may squash commits when merging.

## Review and merge

- A maintainer reviews every pull request and CI must pass.
- We aim to respond promptly, but AI4ROS is a community project — please be patient.
- Maintainers may close pull requests that are stale, out of scope or inconsistent with the project's direction.

## License of contributions

By contributing, you agree that your contributions are licensed under the license of the repository you contribute to: MIT for most AI4ROS projects and Apache-2.0 for `chatbot_ros`. You retain copyright to your work.

## Questions

For usage questions and support, see [SUPPORT.md](SUPPORT.md).
