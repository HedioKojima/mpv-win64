# MPV Player Win64 Build

## Installation
Grab and extract the All-in-One archive from <https://github.com/HedioKojima/mpv-win64/releases>  
**Bleeding Edge** weekly build is based on the git trunk code of mpv, FFmpeg and libplacebo. It includes the newest features and bug fixes but may be less stable  
Only the **x86-64-v3** build is produced; it is optimized for CPUs that support the AVX2 instruction set, this includes most CPUs after 2013  
All libraries except the MSYS2 toolchain are compiled from their upstream git repositories  
You can also manually install these pacman-based packages if you are using MSYS2  
All my builds are portable

**Release layout**: `dev-x86-64-v3` holds the `-dev` package set (including `ffmpeg-git-dev` static libraries), while `bleeding_edge-x86-64-v3` holds the runtime packages (`luajit`, `mpv-git`, `mcfgthread`) and the All-in-One archives (the 3 newest dated builds plus `All-in-One-MPV-git-latest.7z`)

## Main project site:
<https://mpv.io/>

## Configuration
<https://mpv.io/manual/>  
All your configurations can be saved within the ***portable_config*** subdirectory

## Awesome Links
- [User Scripts from Official](https://github.com/mpv-player/mpv/wiki/User-Scripts)
- [Default MPV Setting](https://github.com/mpv-player/mpv/blob/master/etc/mpv.conf)
- [Default MPV Key Binding](https://github.com/mpv-player/mpv/blob/master/etc/input.conf)
### Lua Plugin
- [uosc](https://github.com/tomasklaen/uosc)
### Shader
- [mpv_PlayKit](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders)
## How to Compile
Fork this repo and build these packages by Github Action  
Run the `toolchain` workflow first: it resolves the newest dated x64-ucrt GCC-MCF archive from gcc-mcf.lhmouse.com, prepares the MSYS2/mingw-w64 cache and publishes the `mcfgthread` package to the `bleeding_edge-x86-64-v3` release  
Then run the `batch-bleeding_edge-weekly` workflow (it also runs weekly on schedule)  
**NOTICE**  
Don't build it on your personal msys2 environment unless it was in sandbox, these shitty scripts will spoil your whole weekend!

## Detail
The FFmpeg and MPV library were built with the following libraries
- ffnvcodec: Nvidia Hardware Accelerated video Encoding/Decoding
- lcms2: Reading ICC Profiles for Your Monitor
- libass/freetype2/fribidi/harfbuzz: Subtitle Support
- luajit: Lua Plugin
- shaderc/spirv-cross/vulkan: GLSL/Vulkan shader compilation and headers/registry for the build
- libplacebo: cloned and built from upstream git inside the mpv job

`mpv.exe` statically links FFmpeg (`avcodec`/`avformat`/`avfilter`/`avutil`/`swscale`/`swresample`) as well as libass, libplacebo, shaderc, spirv-cross, lcms2, freetype2, fribidi and harfbuzz. At runtime the portable bundle only needs `mpv.exe`, `lua51.dll`, `libmcfgthread-2.dll` and `luajit.exe` (the latter is not required by mpv). A working Vulkan driver (`vulkan-1.dll`) from your GPU driver is required for Vulkan output.
