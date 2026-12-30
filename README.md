# magic-ncnn-android

预编译的 ncnn 共享库（仅 `arm64-v8a`，CPU 兼容方案），通过 JitPack 提供给 `magic-ncnn` / `magic-asr` / `magic-poker` 使用，避免把 `libncnn.so` 放进 uni-app 项目随云打包上传。

## 用法

JitPack 构建完成后，在 `uni_modules/magic-ncnn/utssdk/app-android/config.json` 中引用：

```json
{
  "abis": ["arm64-v8a"],
  "minSdkVersion": 29,
  "dependencies": [
    "com.github.<你的GitHub账号>:<本仓库名>:<tag>"
  ]
}
```

然后删除项目内 `uni_modules/magic-ncnn/utssdk/app-android/libs/` 目录（本地 `libncnn.so` 已由本仓库 AAR 提供）。

## 内容

- `src/main/jniLibs/arm64-v8a/libncnn.so`：ncnn 共享库
- 无 Java/Kotlin 源码，仅打包为 AAR（`jni/arm64-v8a/libncnn.so`）
