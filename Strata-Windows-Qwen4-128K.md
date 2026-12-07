# Windows 上用 Strata 跑 Qwen4-35B-A3B UD-Q4_K_XL

适用于已经装好 **Strata 桌面版和 Q4 Lite CUDA 引擎**的 Windows 机器。示例目录是 `D:\Strata-Qwen4`，建议预留约 **70 GB** 磁盘空间。换盘时同步修改命令和 JSON 中的路径。

参考速度来自 Linux 上的 RTX 5080 16 GB，使用 Strata 0.2.28、Control 0.1.75.2 和 Q4 Lite CUDA 13 引擎 0.1.75.1。 [Strata Windows 说明](https://github.com/Niko1221/Strata/blob/v0.2.28/docs/INSTALL.md) · [Unsloth Qwen4 指南](https://unsloth.ai/docs/models/qwen4)

## 1. 创建文件夹

打开 Windows PowerShell，按顺序**逐条执行**。

1. 创建工作目录。

   ```powershell
   New-Item -ItemType Directory -Force -Path 'D:\Strata-Qwen4'
   ```

2. 创建 Control 目录。

   ```powershell
   New-Item -ItemType Directory -Force -Path 'D:\Strata-Qwen4\control'
   ```

3. 创建模型目录。这条命令会一并创建中间的 `data` 和 `models`。

   ```powershell
   New-Item -ItemType Directory -Force -Path 'D:\Strata-Qwen4\data\models\qwen4-35b-a3b'
   ```

4. 创建配置目录。

   ```powershell
   New-Item -ItemType Directory -Force -Path 'D:\Strata-Qwen4\install'
   ```

## 2. 用浏览器下载文件

1. 点击 [Windows Control 0.1.75.2 ZIP](https://github.com/Niko1221/Strata/releases/download/v0.2.28/strata-control-0.1.75.2-windows-x86_64.zip) 下载。用资源管理器解压到 `D:\Strata-Qwen4\control`。解压后，`strata.py`、`setup.py` 和 `python` 文件夹应直接位于 `control` 下。这份 Control 自带 Python 3.12.15。
2. 下载以下两个 GGUF，保存到 `D:\Strata-Qwen4\data\models\qwen4-35b-a3b`，保留原文件名。

   - [Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/85a51187d937d87d799be9a10fa30732ee31432c/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf)，**24.72 GB**，主权重。
   - [Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/85a51187d937d87d799be9a10fa30732ee31432c/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf)，**11.52 GB**，PLE 查找表。

## 3. 转换和准备模型

在同一个 PowerShell 窗口逐条执行下面三步。已有 Q4 Lite 按默认方式安装时，Control 会从 `%LOCALAPPDATA%\Strata\components` 找引擎。只有引擎装在自定义位置时，才需要先设置 `$env:STRATA_COMPONENTS_DIR = '实际的 components 根目录'`。

1. 指定模型配置保存目录。

   ```powershell
   $env:STRATA_INSTALL_DIR = 'D:\Strata-Qwen4\install'
   ```

2. 启用 Control 的模型准备模式。

   ```powershell
   $env:STRATA_CONTROL_INSTALL = '1'
   ```

3. 执行下面这条命令，从第一分片生成 `trunk40.gguf`，然后生成 pack、tokenizer、专家排序表，并联网准备 MTP。 [Strata 的 Qwen4 GGUF 准备代码](https://github.com/Niko1221/Strata/blob/v0.2.28/terminal/setup.py)

   ```powershell
   & 'D:\Strata-Qwen4\control\python\python.exe' 'D:\Strata-Qwen4\control\setup.py' --setup --no-start --yes --family qwen4-35b-a3b --model UD-Q4_K_XL --gguf-dir 'D:\Strata-Qwen4\data\models\qwen4-35b-a3b' --data-dir 'D:\Strata-Qwen4\data' --context 131072 --kv int8 --backend cuda --gpu 0 --vision no --effort off --loop off --mtp on --source huggingface
   ```

完成后，用资源管理器查看以下产物。文本模式下如果只出现缺少 `mmproj-BF16.gguf` 的提示，可以继续按下表核对。

| 位置 | 应有产物 |
|---|---|
| `D:\Strata-Qwen4\data\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL` | `trunk40.gguf`、`expert-profile-40x256.bin`、`mtp-rt\dense.bin`、`mtp-rt\experts.bin` |
| `D:\Strata-Qwen4\data\packs\qwen4-35b-a3b-ud-q4_k_xl` | `dense.bin`、`tokenizer\vocab.json` |
| `D:\Strata-Qwen4\install` | `strata-qwen4-35b-a3b-ud-q4_k_xl.json` |

准备程序内部用 `qwen4_split_gguf.py` 转换主干，再用 `iq_pack.py --compat-bf16` 生成 pack。完成上面的转换后，直接进入 JSON 步骤。

## 4. 128K JSON 原文

用以下内容替换 `D:\Strata-Qwen4\install\strata-qwen4-35b-a3b-ud-q4_k_xl.json`，以 UTF-8 保存。先另存一份 Control 生成的原配置，以便对照路径。这里用正斜杠书写 Windows 路径。桌面版靠 `strata-*.json` 文件名发现模型。

```json
{
  "exe": "component:strata-q4-lite",
  "arch": "qwen4exp",
  "model_name": "qwen4-35b-a3b-ud-q4_k_xl",
  "cwd": "D:/Strata-Qwen4",
  "tokenizer": "D:/Strata-Qwen4/data/packs/qwen4-35b-a3b-ud-q4_k_xl/tokenizer",
  "log": "D:/Strata-Qwen4/install/strata-qwen4-35b-a3b-ud-q4_k_xl.log",
  "host": "127.0.0.1",
  "port": 18080,
  "gpu": 0,
  "gpus_asked": true,
  "parallel": 1,
  "lib_dirs": [],
  "shape_title": "Qwen Qwen4-35B-A3B",
  "state_epoch": 1,
  "drafting": "off",
  "effort": "off",
  "thinking": "off",
  "ui_thinking_written": "off",
  "own_gguf_dir": "D:/Strata-Qwen4/data/models/qwen4-35b-a3b",
  "qwen4_mtp": "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/prepared/UD-Q4_K_XL/mtp-rt",
  "qwen4_mtp_mode": "on",
  "qwen4_mtp_spec": 2,
  "ui_context_chosen": true,
  "ui_vision_chosen": true,
  "ui_vision_enabled": false,
  "ui_resource_profile": "performance",
  "vram_reserve_mib": 256,
  "args": [
    "--pack", "D:/Strata-Qwen4/data/packs/qwen4-35b-a3b-ud-q4_k_xl",
    "--native", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/prepared/UD-Q4_K_XL/trunk40.gguf",
    "--native-dense-gguf", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/prepared/UD-Q4_K_XL/trunk40.gguf",
    "--ple-gguf", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf",
    "--expert-profile", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/prepared/UD-Q4_K_XL/expert-profile-40x256.bin",
    "--expert-cache", "auto",
    "--prefill", "512",
    "--vram-reserve-mib", "256",
    "--kv", "int8",
    "--max-context", "131072",
    "--ple-io", "ram",
    "--kv-resident", "32768"
  ],
  "args_written": [
    "--pack", "D:/Strata-Qwen4/data/packs/qwen4-35b-a3b-ud-q4_k_xl",
    "--native", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/prepared/UD-Q4_K_XL/trunk40.gguf",
    "--native-dense-gguf", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/prepared/UD-Q4_K_XL/trunk40.gguf",
    "--ple-gguf", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf",
    "--expert-profile", "D:/Strata-Qwen4/data/models/qwen4-35b-a3b/prepared/UD-Q4_K_XL/expert-profile-40x256.bin",
    "--expert-cache", "auto",
    "--prefill", "512",
    "--vram-reserve-mib", "256",
    "--kv", "int8",
    "--max-context", "131072",
    "--ple-io", "ram",
    "--kv-resident", "32768"
  ]
}
```

`exe` 里的 `component:strata-q4-lite` 指向组件包。实际运行 GGUF 的是包内的 `strata.exe`。顶层的 `qwen4_mtp_spec: 2` 启动时会转成 `--spec 2`。这里将 `arch` 写成 `qwen4exp`，让 0.2.28 的桌面版发现逻辑从 `--max-context` 读到 128K；组件引用仍然会识别出这是 Qwen4。 [0.2.28 模型发现代码](https://github.com/Niko1221/Strata/blob/v0.2.28/terminal/strata_control/models.py) · [引擎配置说明](https://github.com/Niko1221/Strata/blob/v0.2.28/docs/SETTINGS.md)

## 5. 让桌面 GUI 使用 JSON

1. 退出正在运行的 Strata 桌面版。
2. 在资源管理器地址栏输入 `%LOCALAPPDATA%\Strata\install` 并回车。这是桌面版的默认配置目录。如果目录尚未创建，在 `%LOCALAPPDATA%\Strata` 下新建 `install`。如果桌面版已指定其他安装目录，就用那个目录。
3. 将第 4 节保存的 `strata-qwen4-35b-a3b-ud-q4_k_xl.json` 复制到该目录，文件名保持原样。有同名文件时先备份。
4. 从开始菜单打开 Strata，进入 **Models → Qwen4-35B-A3B → UD-Q4_K_XL**。确认 **128K**、**MTP On**、视觉关闭、**Full performance**，然后点 **Load**。

**Expert settings → Open settings file** 可以查看桌面版实际读取的 JSON。若界面提示需要准备或下载，先核对第 3 节生成的路径。启用后，在日志核对 `strata.exe`、`--max-context 131072`、`--kv-resident 32768` 和 `--spec 2`。0.2.28 的界面可能把 `qwen4_mtp_spec` 标为未知键，实际深度以引擎日志为准。 [桌面版配置读取代码](https://github.com/Niko1221/Strata/blob/v0.2.28/app/host/server/native-control.mjs) · [JSON 检查器](https://github.com/Niko1221/Strata/blob/v0.2.28/app/host/server/run-config-check.mjs)

## 6. 用 PowerShell 直接运行 Strata

命令行启动之前，先在 GUI 卸载模型以腾出显存。以下两种方式任选其一。

### 6.1 直接用 JSON 启动 WebUI

```powershell
& 'D:\Strata-Qwen4\control\bin\strata.cmd' serve --profile 'D:\Strata-Qwen4\install\strata-qwen4-35b-a3b-ud-q4_k_xl.json'
```

浏览器打开 [Strata 本地 WebUI](http://127.0.0.1:18080/)。OpenAI 兼容 API 的 Base URL 为 `http://127.0.0.1:18080/v1`。

### 6.2 直接调用引擎里的 strata.exe

下面是默认组件目录下的 Windows CUDA 13 引擎 0.1.75.1。如果你的版本或安装位置不同，只改命令开头的 `strata.exe` 路径。原生 `--serve` 使用 stdin/stdout 传输 token ID。使用网页或 HTTP API 时，运行第 6.1 节的命令。 [Strata 服务与原生引擎的通信代码](https://github.com/Niko1221/Strata/blob/v0.2.28/terminal/serve/server.py)

```powershell
& "$env:LOCALAPPDATA\Strata\components\shapes\q4_lite\engine\0.1.75.1-windows-x86_64-cuda-cuda13\strata.exe" --serve --pack 'D:\Strata-Qwen4\data\packs\qwen4-35b-a3b-ud-q4_k_xl' --native 'D:\Strata-Qwen4\data\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL\trunk40.gguf' --native-dense-gguf 'D:\Strata-Qwen4\data\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL\trunk40.gguf' --ple-gguf 'D:\Strata-Qwen4\data\models\qwen4-35b-a3b\Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf' --expert-profile 'D:\Strata-Qwen4\data\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL\expert-profile-40x256.bin' --expert-cache auto --prefill 512 --vram-reserve-mib 256 --kv int8 --max-context 131072 --ple-io ram --kv-resident 32768 --conversation-cache-mib 30720 --mtp 'D:\Strata-Qwen4\data\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL\mtp-rt' --spec 2 --spec-min-p 0.5
```

`--conversation-cache-mib 30720` 是参考实测时为约 124 GiB RAM 的机器使用的会话缓存预算。如果可用 RAM 更少，可减小该值，或用第 6.1 节让 Control 选择预算。

## 7. 参考速度与 Windows 核对项

下表为 **Linux / RTX 5080 16 GB / UD-Q4_K_XL / 128K 容量**实测。单流、关闭思考、贪心解码，测试请求未复用提示词缓存。短测每条生成 384 tokens，长测生成 512 tokens。

| 请求 | 实际输入 tokens | Prefill（tok/s） | Decode（tok/s） |
|---|---:|---:|---:|
| 英文故事 | 60 | 380.5 | 193.3 |
| 代码 | 62 | 354.3 | 218.2 |
| 中文科普 | 57 | 313.9 | 191.8 |
| 长代码输入 | 120,063 | 1,840.5 | 195.2 |

长请求的 prefill 用了 **65.23 秒**，首 token 约 **65.33 秒**，随后生成用时约 **2.62 秒**。Prefill 和 decode 分开计时，Windows 尚无对应实测结果。 [短测记录](results/unsloth-ud-q4_k_xl-128k-mtp2.jsonl) · [长测记录](results/unsloth-ud-q4_k_xl-128k-mtp2-long.jsonl)

Windows 首次启动时，用日志核对以下两项。 [Strata Windows 驱动和显存设置说明](https://github.com/Niko1221/Strata/blob/v0.2.28/docs/INSTALL.md) · [Strata Qwen4 与 PLE 说明](https://github.com/Niko1221/Strata/blob/v0.2.28/docs/QWEN4_35B.md)

- **显存预留。** 256 MiB 是本次 Linux 实测值。如果 Windows 桌面占用显存较多并出现分配失败或明显换页，可先把 JSON 的 `vram_reserve_mib` 和两组参数中的 `--vram-reserve-mib` 同步改为 1024，再复测。
- **PLE 读取。** 参考配方把约 11.52 GB 的 PLE 锁在 RAM。检查日志里的实际读取方式。如果 Windows 无法锁页或 RAM 不足，可以把两处 `--ple-io` 一起改为 `mmap` 后重试，并重新测速度。

首次准备完成后，现有 JSON 用 `trunk40.gguf`、pack、MTP 和原始第二分片启动。原始第一分片占 **24.72 GB**，如果之后需要重建主干或 pack，会再次用到它。
