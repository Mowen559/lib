# DeepCloud External Runtime Dependencies (`Mowen559/lib`)

外置开源运行时依赖库（供 DeepCloud 纯白盒 DSL 工具包按需下载，不内置于宿主客户端）。

## TVBox 跨端运行时依赖 (`tvbox/`)

- **Android / Android TV / HarmonyOS 2~4**：`tvbox/tvbox-runtime-deps-android.jar`（DEX + `libquickjs.so` `arm64-v8a` & `armeabi-v7a`）
- **PC (Windows / macOS / Linux JVM)**：`tvbox/tvbox-runtime-deps-jvm.jar`
- **HarmonyOS NEXT (纯血鸿蒙)**：本地运行 HTTP / JS / Python 源；`.dex` / `.so` 源通过 DSL `lanRpc` 委托局域网内 Android / TV 节点执行。
- **PC 中立垫片与清单（免系统 javac）**：	vbox/tvbox-jar-shims.jar（MIT）与 	vbox/tvbox-runtime-manifest.json
