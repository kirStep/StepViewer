    StepViewer v2.4

A portable, lightweight 3D/CAD viewer for Windows and Linux (x64).

Author: KirStep — — https://github.com/kirStep

   Platform Requirements

- Windows (x64): Windows 10 / 11 with OpenGL 3.3+ compatible GPU.
- Linux (x64): X11 display server (or Wayland with "XWayland" enabled), OpenGL 3.3+ drivers, and GTK 3 (libgtk-3-0) for native file dialogs.
  - Extract the archive and run ./StepViewer from the extracted folder.
  - Pure Wayland sessions without XWayland are not supported because OpenCASCADE (`Xw_Window`) requires X11/GLX.
- macOS (x64)
- macOS 11.0 Big Sur or newer (Intel x64, or Apple Silicon via Rosetta 2) with OpenGL 3.2+ support.
- Unpack the archive (StepViewer-v2.4.0-macos-x64.tar.gz) and double-click `StepViewer.app`.
- Because the app is ad-hoc signed, Gatekeeper may block the first launch. Clear the quarantine flag in Terminal before opening:
  ```bash
  "xattr -cr Step_Viewer"
  
   License:
StepViewer is distributed under the BSD 3-Clause License.
See [LICENSE.txt](LICENSE.txt) for the full terms.

In short:
- You may use, modify, and redistribute StepViewer, including for
  commercial purposes, provided that you retain the copyright notice and
  the license text, and do not use the author's name to endorse derived
  products without permission.
- The author is not liable for any damage, data loss, or consequences
  arising from the use of the software, including reckless or improper
  use. The user assumes full responsibility for any actions performed
  with the software.

Third-party components are distributed under their own licenses:
- OCCT — LGPL 2.1 with OCCT Exception
- Dear ImGui — MIT
- GLFW — zlib
- stb — MIT
- msf_gif — MIT
- nfde — zlib

See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt),
[LICENSE-LGPL-2.1.txt](LICENSE-LGPL-2.1.txt), and
[LICENSE-OCCT-EXCEPTION.txt](LICENSE-OCCT-EXCEPTION.txt) for the full texts.

## Donations
StepViewer is free to use. If it saved you time, you can buy the author a latte — donations are welcome but are not a condition of use:
- Boosty: https://boosty.to/kirstep
- YooMoney: https://yoomoney.ru/to/4100119708919153
- GitHub Profile: https://github.com/kirStep
