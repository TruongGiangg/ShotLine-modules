# ShotLine

A small, fast screenshot tool for Windows 10 and 11: capture, annotate, pin to the screen, record video, read text, and translate or rewrite text with the AI of your choice. In English, Japanese and Vietnamese.

## Download

Get the files from the [latest release](https://github.com/TruongGiangg/ShotLine-modules/releases/latest).

| File | Use |
| --- | --- |
| `ShotLine_win_setup_amd64.exe` | Installer |
| `ShotLine_<version>_portable_x64.exe` | Portable, nothing to install |
| `ShotLine_<version>_portable_with_OCR_x64.exe` | Portable with the text recognition module |

The files are not code-signed, so Windows SmartScreen may show a warning.

An installed copy looks here for a newer version once a day and tells you about it. Settings > Update checks at once and has the switch for it. Nothing is uploaded.

ShotLine is under the [MIT License](LICENSE) and is based on [sniplite](https://github.com/MrTangLuyao/sniplite).

## Text recognition module

The release `ocr-2` holds the optional text recognition module. ShotLine downloads it by itself when it is switched on in the installer or installed under Settings > OCR, and checks each program and model file against a SHA-256 of its own before using it. There is nothing to do with these files by hand.

## Made by others

Everything in the module is the work of others, passed on unchanged. The license texts are inside the zip.

- **ONNX Runtime 1.26.0**, Copyright (c) Microsoft Corporation, MIT License: https://github.com/microsoft/onnxruntime
- **Microsoft Visual C++ runtime** (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`, `msvcp140_1.dll`), Copyright (c) Microsoft Corporation. Not open source: redistributed under its license terms: https://learn.microsoft.com/cpp/windows/redistributing-visual-cpp-files
- **PP-OCRv6 models** of PaddleOCR, Copyright (c) PaddlePaddle Authors, Apache License 2.0: https://github.com/PaddlePaddle/PaddleOCR
- The models in ONNX form as published by **RapidOCR**, Apache License 2.0: https://github.com/RapidAI/RapidOCR
- Packaged by **sniplite**, MIT License: https://github.com/MrTangLuyao/sniplite
