# OGPlay FFmpeg Prebuilt SDK

此仓库保存 OGPlay 用于播放游戏 CG 和解码音频的裁剪版 FFmpeg SDK，以及生成和验证 SDK 的
构建工具。OGPlay 通过 `third_party/ffmpeg-prebuilt` 使用 SDK。二进制和清单由
`tools/build_ffmpeg.py` 生成，构建流程见[维护手册](tools/README.md)。

| 平台 | 工具链 | 最低系统 | 验证状态 |
| --- | --- | --- | --- |
| iOS arm64 | Xcode 26.3 / iPhoneOS 26.2，Apple clang 17 | iOS 14.0 | 仅链接验证，未在设备运行 |

## 布局

```text
include/                公共头（各平台共用）+ manifest.json
licenses/               FFmpeg 许可证（各平台共用）+ manifest.json
<platform>/
  manifest.json         源码 tag/commit、configure 参数、组件、库版本、依赖、逐文件 SHA-256
  exports.txt           导出符号列表
  lib/ogplay_ffmpeg.framework/          iOS 真机 arm64
  lib/libogplay_ffmpeg.dylib            macOS
  lib/libogplay_ffmpeg.so               Android
  lib/libogplay_ffmpeg.so               Linux x64
  bin/ogplay_ffmpeg.dll                 Windows 运行时
  lib/ogplay_ffmpeg.lib                 Windows 导入库
```

已发布平台以各平台目录是否存在为准，详细事实以对应 `manifest.json` 为准。
平台清单的 `shared_licenses` 指向根目录 `licenses/`。

## 内容

单一共享库 `ogplay_ffmpeg` 内含 avformat、avcodec、swscale、swresample、avutil，只导出
FFmpeg 公共 API；编译期直接链接使用，不需要也不支持运行时按名称加载 FFmpeg。
目标组件包括 `mov`、`mp3`、`ogg` demuxer 和 `h264`、`mpeg4`、`h263`、`aac`、
`mp3float`、`vorbis` 解码器，另含相应 parser。无 protocol，媒体必须经自定义
`AVIOContext` 读入。依赖只有系统库。

- macOS 的 install name 为 `@rpath/libogplay_ffmpeg.dylib`，最低系统版本见清单。
- Windows 使用 MSVC 动态 CRT（`/MD`）。
- Android 支持 `arm64-v8a`，最低 API 23，ELF 加载段按 16 KiB 对齐。
- Linux 支持 x86_64（glibc），库的 SONAME 为 `libogplay_ffmpeg.so`。

## 校验

```sh
python3 tools/build_ffmpeg.py verify
```

## 许可证与源码

FFmpeg 以 LGPL-2.1-or-later 发布，许可证统一放在根目录 `licenses/`；单独分发任一平台时
须一并携带该目录。对应源码为 [`ffmpeg.json`](ffmpeg.json) 固定的上游 FFmpeg
提交，构建参数见平台清单的 `configure_args`。维护者可用 `sync` 将源码取到
本地 `ffmpeg/`。源码和 `.local/` 下的构建输出均由 Git 忽略。

## Linux x64 验证（2026-12-05）

发布基线为 Ubuntu 24.04、目标 glibc ≥ 2.38；本次在 Ubuntu 24.04.4、glibc 2.39 上，
使用 `Ubuntu clang version 18.1.3 (1ubuntu1)` 构建。C 编译、共享库链接与消费冒烟均使用
Clang，binutils 与 NASM 2.16.01 保持原流程；保留 x86 汇编，不启用 LTO 或额外的 CPU 调优。

- `all --platform linux-x64` 完整执行构建、打包、冒烟和全部平台清单校验，耗时 83.36 秒。
- x86-64 ELF、SONAME `libogplay_ffmpeg.so`、无调试段和无本机构建路径检查通过；
  `exports.txt` 与替换前逐字节相同，仍为 962 个公共导出，组件与裁剪集合相同。
- 动态依赖仍只有 `libc.so.6`、`libm.so.6`，最高动态 GLIBC 引用仍为 `GLIBC_2.38`。
  构建生成的五个静态归档中，全部对象均以 ELF 魔数开头，无 LLVM bitcode。
- 9 个样本全部符合预期：7 个成功解码，HEVC 视频及 Opus 音频两个样本按预期报告
  `unsupported`；帧数、RGBA 转换、音频参数及 seek 检查通过。
- `lib/libogplay_ffmpeg.so` 从 6,468,648 字节变为 5,931,344 字节，减少 537,304 字节
  （8.31%）。公共头文件、许可证与其他平台的制品及清单保持逐字节相同。

完整日志、耗时及比较记录分别位于忽略的 `.local/clang-linux-x64-build.log`、
`.local/clang-linux-x64-build.time` 和 `.local/clang-linux-x64-validation.json`。

## iOS arm64

iOS 包为动态 `ogplay_ffmpeg.framework`，保持 LGPL 动态链接；install name 为
`@rpath/ogplay_ffmpeg.framework/ogplay_ffmpeg`。消费方无需额外宏，使用共用头文件，
添加 `-F ios-arm64/lib -framework ogplay_ffmpeg`，并在 App 中嵌入 framework、配置其
运行时 rpath；签名由 App 打包统一完成，本仓库不额外签名。

交叉配置、功能裁剪和 aarch64 汇编与 macOS 一致；962 个公共导出及 `exports.txt`
与 macOS arm64 逐字节一致。全部对象和 framework 的 arm64、IOS/minos 14.0/sdk 26.2、
无 bitcode/本机路径、导出及系统依赖检查通过，全部六平台清单校验通过。
现有 `tests/smoke.c` 已链接 iOS framework，**仅链接验证，未在设备运行**；
运行时组件、解码样本及 seek 冒烟留到 OGPlay iOS App 上真机验证。
