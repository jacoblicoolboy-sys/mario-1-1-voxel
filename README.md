# 超级马里奥 1-1（体素版）· Windows x64

把《超级马里奥兄弟》1-1 关卡用体素风格重新实现的可运行版本（Electron + WebGPU）。

- 版本：`1.0.0`
- 作者：阿祖
- 平台：Windows x64
- 许可：MIT（见包内文件）

---

## 一、下载

二进制包 **不放在仓库里**（123MB 超过 GitHub 单文件 100MB 限制），请在 Releases 页面下载：

下载页：https://github.com/jacoblicoolboy-sys/mario-1-1-voxel/releases/latest

| 文件 | 大小 | 解压后 |
| --- | --- | --- |
| Win64 压缩包（`*.zip`） | 123.1 MB | 约 308.8 MB |

> 文件名说明：你手里的文件叫 `马里奥1-1体素版-Win64.zip`，但 GitHub 在上传 Release 附件时，会把文件名里的非 ASCII 字符（中文等）自动替换成点号，所以页面上可能显示成 `1-1.-Win64.zip` 这类样子。这是 GitHub 服务端的附件命名规则，和文件内容无关，SHA256 不变。

SHA256（下载后可校对）：

```
AFDC61A1BAAD285610587571A9A448EEEBAAF05F9294AD291C9D2FCCA607DC8D
```

校验命令（把文件名换成你下载后的实际名字）：

```
certutil -hashfile 下载的包.zip SHA256
```

---

## 二、运行

1. 解压 zip
2. 进入 `Mario-1-1-win32-x64\` 目录
3. 双击 **`Mario-1-1.exe`**

首次启动会加载 WebGPU / WASM 资源，比平时慢几秒，属正常。

---

## 三、环境要求

- Windows 10 / 11 64 位
- 显卡支持 WebGPU（D3D12）或 Vulkan，建议独立显卡
- 免安装：不需要装 Node.js，不用联网，解压即用

若画面异常 / 卡顿，先尝试更新显卡驱动；仍不行时检查浏览器内核是否启用了 GPU 加速（本构建基于 Chromium）。

---

## 四、技术构成（包内可见）

- 外壳：Electron 33 + electron-packager 打的 Win64 包（`Mario-1-1.exe` 约 188MB，内含 Chromium）
- 渲染：WebGPU / wgpu（`wgpu_wasm_bg.wasm`）
- 物理：Rapier（`rapier*.wasm`）
- 贴图：Basis Universal 纹理压缩（`basis_transcoder*.wasm`）
- 业务代码位于 `resources/app/dist/`，入口 `resources/app/main.js`

---

## 五、版权与说明

- 马里奥（Super Mario）相关角色、美术与音乐版权归 **任天堂** 所有；本作为非官方同人 / 学习用途实现，与任天堂无关。
- 包内 `LICENSES.chromium.html` 为 Chromium 及其依赖的开源许可。
- 请勿将本包用于商业用途。

---

## 六、仓库说明

仓库只放说明文档；`*.zip` / `*.exe` / `Mario-1-1-win32-x64/` 已在 `.gitignore` 中排除，避免把上百 MB 的二进制误提交。
