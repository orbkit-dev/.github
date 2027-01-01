<p align="center">
  <img src="https://raw.githubusercontent.com/orbkit-dev/.github/main/profile/banner.svg" width="100%" alt="OrbKit: open source tools for PlayStation 4 and 5 homebrew">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/runs%20on-PS4%20%7C%20PS5-3355dd" alt="Runs on PS4 and PS5">
  <img src="https://img.shields.io/badge/licence-open%20source-3355dd" alt="Open source">
  <a href="#proudly-vibecoded"><img src="https://img.shields.io/badge/proudly-vibecoded-7844ff" alt="Proudly vibecoded"></a>
</p>

**Write C and C++ for the PlayStation 4 and 5.** OrbKit is a free SDK built on clang, FreeBSD's libc, Mesa and SDL2, and the work that makes one
possible: Sony does not publish its headers, so we work them out from the firmware.

```sh
curl -fsSL https://raw.githubusercontent.com/orbkit-dev/orbsdk/main/get.sh | bash
```

| Repository | What it is |
|---|---|
| 🧰 **[orbsdk](https://github.com/orbkit-dev/orbsdk)** | The SDK. **Start here** |
| 📖 **[orbabi](https://github.com/orbkit-dev/orbabi)** | C headers and manual pages for the system API of both consoles |
| 📏 **[orbdata](https://github.com/orbkit-dev/orbdata)** | The measurements and names that the headers are generated from |
| 🔬 **[orbatlas](https://github.com/orbkit-dev/orbatlas)** | The tool that measures, names and generates them |
| 🎨 **[mesa-ps](https://github.com/orbkit-dev/mesa-ps)** · **[SDL2](https://github.com/orbkit-dev/SDL2)** | Vulkan, OpenGL ES, and picture, sound and pad on the consoles |

### How the parts fit

```mermaid
flowchart LR
  F[console firmware] -->|measured by| A[orbatlas]
  A --> D[orbdata]
  D -->|generates| H[orbabi: headers and manual pages]
  H --> S[orbsdk]
  M[mesa-ps, SDL2] --> S
  S --> P[your program on PS4 and PS5]
```

### Questions and bug reports

All of them go to one place, the repository [community](https://github.com/orbkit-dev/community): [issues](https://github.com/orbkit-dev/community/issues) for what does not work, [discussions](https://github.com/orbkit-dev/community/discussions) for questions and ideas.

### Proudly vibecoded

OrbKit is one person's project, made with a lot of Claude. The ideas and the reasoning are the maintainer's: what gets built, how the parts fit
together and which shortcuts don't belong in the code. AI agents follow that and write most of the code and the documents, this page too.
The maintainer asks why, sends things back when they don't make sense, and then plays the games on real consoles to see if it all works.

The facts about the consoles are not something an LLM made up. The sizes, layouts and limits that the SDK depends on are measured on a real
PlayStation 4 and PlayStation 5, and the functions in the headers are worked out from the consoles' own libraries. The measurements and the
tests are public, so anyone can check them.

<sub>OrbKit is not affiliated with or endorsed by Sony. "PlayStation" is a trademark of Sony Interactive Entertainment Inc.</sub>
