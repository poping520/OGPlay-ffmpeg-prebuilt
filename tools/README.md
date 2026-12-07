# FFmpeg SDK 维护工具

`build_ffmpeg.py` 把 avformat、avcodec、swscale、swresample 和 avutil 静态库
合并成共享库 `ogplay_ffmpeg`，并校验 FFmpeg 公共 API。默认将 SDK 发布到本仓库。

## 固定事实

固定配置记录在 [`ffmpeg.json`](../ffmpeg.json)。

- `sync` 将配置固定的上游 tag 浅克隆到本地 `ffmpeg/`。
  已有 checkout 必须位于固定提交，标签须指向同一提交，工作树须干净。
- demuxer 为 `mov`（含 MP4、M4A、3GP）、`mp3`、`ogg`；decoder 为 `h264`、`mpeg4`、
  `aac`、`mp3float`、`vorbis`；parser 为 `h264`、`mpeg4video`、`aac`、`mpegaudio`、`vorbis`。
  `h263` 解码器由 `mpeg4` 依赖自动带入，列在 `implied_components`。
  实际启用集合必须与“组件 + 隐含组件”**完全相等**，多一个少一个都构建失败。
- 无 protocol、encoder、muxer、filter、device、hwaccel、外部库；不含 GPL/nonfree 组件。
- `consumer_api`：OGPlay 实际调用的函数，构建时检查全部导出。

## 平台

| 平台 | 主机 | 依赖 |
| --- | --- | --- |
| `linux-x64` | Linux x86_64 | Clang、GNU Make、binutils、nasm、Python 3.9+ |
| `macos-arm64` | macOS（Apple Silicon） | Xcode 或 Command Line Tools、Python 3.9+ |
| `macos-x64` | macOS（交叉编译） | 同上，另需 `nasm` |
| `android-arm64` | macOS（交叉编译） | Android NDK r30（`30.0.16248370`）、GNU Make、Python 3.9+、宿主 C 编译器 |
| `windows-x64` | Windows | Visual Studio（C++ x64 工具）、MSYS2（`pacman -S make nasm diffutils`）、Python 3.9+；需开启开发者模式以允许创建符号链接 |

macOS 上脚本一律经 `xcrun` 调用 Xcode 自带的 clang/ar/ranlib/nm/strip/otool/codesign：
Homebrew binutils 等 GNU 工具若排在 PATH 前面，会生成 Apple ld 拒绝的静态库并损坏
Mach-O。x86 目标强制 nasm，不允许静默退回无汇编的慢速 H.264。

Windows 上若当前环境没有 `cl`/`link`/`dumpbin`，脚本用 `vswhere` 找到最新 VS 并加载
`vcvars64.bat`；MSYS2 默认位于 `C:\msys64`，可用 `OGPLAY_MSYS2_ROOT` 指定。configure/make
在 MSYS2 bash 中继承 MSVC 环境运行（`--toolchain=msvc`，`/MD`），合并链接由原生
`link.exe` 按 `dumpbin` 生成的 `.def` 完成。

## 使用

```sh
python3 tools/build_ffmpeg.py all --platform macos-arm64
```

`all` 会先同步源码。单独执行 `build` 前，先运行 `python3 tools/build_ffmpeg.py sync`。
升级 FFmpeg 时在配置中同步更新 tag 与 commit，再同步对应的 checkout。

Linux x64（Ubuntu/Debian 可用 `sudo apt install clang make binutils nasm` 安装依赖）：

```sh
python3 tools/build_ffmpeg.py all --platform linux-x64
```

产物为 `linux-x64/lib/libogplay_ffmpeg.so`，使用 glibc，仅依赖系统库。
构建会检查 x86-64 ELF、SONAME、公共导出，并运行全部解码样本。
发布基线为 Ubuntu 24.04、目标 glibc ≥ 2.38；C 编译、合并链接及消费冒烟均使用系统 Clang，
继续使用 binutils 和 nasm。本次（2026-12-05）工具链为
`Ubuntu clang version 18.1.3 (1ubuntu1)`；962 个导出不变、9 个样本全部符合预期，
最高 GLIBC 引用为 2.38，完整验证数据见根目录 README。

Android `arm64-v8a`（API 23）使用 `ANDROID_HOME/ndk/<版本>` 下的工具链，SDK 默认位于
`~/Library/Android/sdk`。安装清单固定的 NDK 后，在仓库根目录运行：

```sh
python3 tools/build_ffmpeg.py sync
python3 tools/build_ffmpeg.py build --platform android-arm64
python3 tools/build_ffmpeg.py package --platform android-arm64
python3 tools/build_ffmpeg.py verify
```

`build` 输出 `.local/build/android-arm64/stage/sdk/lib/libogplay_ffmpeg.so`，校验 AArch64 ELF、
16 KiB 段对齐、SONAME、公共导出及系统库依赖。Android 样本解码需在设备上运行，当前脚本
的 `smoke` 和 `all` 只支持桌面目标。

Windows PowerShell（在本仓库根目录运行）：

```powershell
# MSYS2 不在默认 C:\msys64 时，设置实际安装路径。
$env:OGPLAY_MSYS2_ROOT = 'D:\01_software\msys64'
python tools/build_ffmpeg.py all --platform windows-x64
```

MSYS2 的依赖需先在其终端中安装：`pacman -S --needed make nasm diffutils`。

`all` 依次执行 `sync`、`build`、`package`、`smoke`、`verify`。最后一步检查仓库内所有
已打包平台。各命令也可单独运行。

| 命令 | 作用 |
| --- | --- |
| `sync` | 取得并校验固定的上游源码 |
| `print-config --platform P` | 打印 configure 参数 |
| `build --platform P` | 清空并重建 `.local/build/P/`：configure、make、组件检查、合并链接、导出/依赖检查 |
| `package --platform P` | 把 `.local/build/P/stage` 写入 SDK 目录：平台目录整体替换，公共头不一致时拒绝 |
| `smoke --platform P` | 用 prebuilt 中的包编译 `tests/smoke.c`，核对运行时组件并解码全部样本 |
| `verify` | 校验 prebuilt 仓库全部清单、文件哈希及源码 commit 一致性 |

`--prebuilt` 默认指向本仓库根目录，也可指定 `.local/` 下的另一个 Git 工作树来暂存
验证包。升级 FFmpeg 导致公共头变化时，`package` 需要 `--replace-headers`，这也允许
更新共享许可证。所有平台都要使用新版本重新构建。

## 构建时的机器检查

1. 源码 commit 与 `ffmpeg.json` 一致且无本地修改。
2. `config_components.h` 中启用的组件与配置完全相等。
3. 合并库的导出集合等于静态库中全部公共符号（`av_`/`avcodec_`/…前缀，排除
   `avpriv_`/`ff_` 私有符号），且包含全部 `consumer_api`。
4. 依赖只能是系统库：macOS 仅 `libSystem`；Windows 仅系统 DLL 与 MSVC 运行时；
   Android 仅允许 `libc.so`、`libdl.so`、`libm.so`。
5. 合并库不含构建目录、源码目录或用户主目录路径：`--prefix` 固定为占位值 `/ogplay-ffmpeg`，
   实际经 `DESTDIR` 安装到 `.local/build/<平台>/install`，因为 configure 参数会被原样记录进库；
   源码经 `src` 符号链接以相对路径编译；Windows DLL 只记录 PDB 文件名。
6. 冒烟：运行时版本与头文件版本一致；运行时 decoder/demuxer 与配置一致；没有
   encoder/muxer/protocol；样本按 [`tests/samples/samples.json`](../tests/samples/samples.json)
   判定视频帧数、尺寸、RGBA 转换，以及音频采样率、声道和 PCM 样本数。有视频时在视频流
   上验证 seek，纯音频样本在音频流上验证。未编入的编码必须按流类型和编码名报告 `unsupported`。

## 新增编码

只在 OGPlay 实际遇到未支持编码（运行时报告 `unsupported` 及编码名）时扩充：

1. 在 `ffmpeg.json` 的 `components` 中加入 decoder（及对应 parser）；若 configure 自动带入
   其他组件，构建会列出差异，确认后写入 `implied_components`。
2. 在 `tests/samples/` 用合成源生成小样本，加入 `samples.json`；若该编码原先充当
   `unsupported` 样本，换一个仍未编入的编码。
3. 在每个平台运行 `all`，把 prebuilt 仓库的变化一并提交。

## 许可证

产物为 LGPL-2.1-or-later 的 FFmpeg 动态库；prebuilt 根目录 `licenses/` 共用一份 FFmpeg 的
`COPYING.LGPLv2.1` 与 `LICENSE.md`，统一为 LF 换行并附文件哈希清单。平台清单通过
`shared_licenses` 引用该目录，记录源码 tag、commit 与完整 configure 参数。
单独分发任一平台时须一并携带共享许可证目录。
对应源码为 `ffmpeg.json` 固定的上游提交及本仓库构建脚本。

## iOS arm64

Xcode 26.3 / iPhoneOS 26.2，最低 iOS 14.0，仅真机 arm64：

```sh
python3 tools/build_ffmpeg.py sync
python3 tools/build_ffmpeg.py build --platform ios-arm64
python3 tools/build_ffmpeg.py package --platform ios-arm64
python3 tools/build_ffmpeg.py smoke --platform ios-arm64
python3 tools/build_ffmpeg.py verify
# 等价的完整流程：python3 tools/build_ffmpeg.py all --platform ios-arm64
```

通过 `xcrun --sdk iphoneos --show-sdk-path` 和 `-f clang` 获取 SDK/编译器。
configure 使用 `--enable-cross-compile --target-os=darwin --arch=aarch64`，保留汇编。
相对 `ios-sdk` 链接避免 FFmpeg 的配置字符串记录本机路径，生成的汇编专用预包含头
只补充 `.build_version` 的 SDK 版本，不修改上游源码。构建逐对象验证 IOS、arm64、
minos 14.0、sdk 26.2，拒绝 bitcode/本机路径，导出列表必须逐字节匹配 macOS arm64。

发布物为 `ios-arm64/lib/ogplay_ffmpeg.framework/`，含二进制与 `Info.plist`。
使用导出白名单和与 macOS 相同的 strip 规则，但不调用 codesign；链接器自动产生的
ad-hoc 签名保留。`verify` 校验全部平台清单；`smoke` 仅编译链接现有 `tests/smoke.c`，
产物位于 `.local/build/ios-arm64/smoke/`，不运行、不连接设备。
运行时冒烟留到 OGPlay iOS App 上真机验证。
