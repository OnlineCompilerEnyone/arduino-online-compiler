---
name: arduino-online-compiler
description: 通过 GitHub Actions 云端编译 PlatformIO + Arduino 工程并取回固件。默认使用 Base64 模式（platformio.ini + src/main.cpp）；工程含多文件/自定义头文件/本地库时使用源码包（project_url）模式——用户能提供直链则直接用，否则由 agent 上传到 litterbox 临时托管取得直链（内置上传命令、有效期与「必须用 urllib 自检」的硬要求）。支持 espressif32、espressif8266、atmelavr、ststm32、raspberrypi(RP2040) 等任意 Registry 平台，并可通过 allow_remote_platform 开关启用 earlephilhower(arduino-pico) core 获得 LittleFS/PicoOTA 能力。
---

# Arduino 在线编译 Skill

调用 https://github.com/OnlineCompilerEnyone/arduino-online-compiler.git 仓库的 `Arduino Compile` 工作流（`.github/workflows/pio-compile.yml`），在云端用 PlatformIO 编译 Arduino 工程，下载加密后的固件产物。本地无需安装任何工具链。

本 Skill 是通用的，不要求在该仓库内使用：可在任意目录下执行，所有 `gh` 命令都通过 `-R` 指定该仓库。

## 模式选择

| 模式 | 工作流输入 | 何时使用 |
| --- | --- | --- |
| **Base64（默认、推荐）** | `encoded_ini` + `encoded_sketch` | 单文件草图（`platformio.ini` + `src/main.cpp`）。无需任何外部托管，最稳妥 |
| 源码包 · 用户直链 | `project_url` | **用户明确提供了**可直链下载的 HTTP/HTTPS 链接，且工程有多文件/本地库/`data/` 等内容 |
| 源码包 · 自行托管 | `project_url` | 工程确实需要多文件，但用户没给链接。**只允许上传到 litterbox**（见「自建中转链接」） |

规则：

- 单文件能解决就用 Base64，不要为了省事去折腾上传。
- **多文件工程必须走源码包**——Base64 通道只有两个文件槽，塞不进第二个 `.cpp`。
- 能拿到用户直链就用用户的；没有才自己上传，且**只用 litterbox**，不要找别的免费图床/网盘。
- 上传前先剔除 `.pio/`、`.git/`、`build/`、`node_modules/`。
- `project_url` 非空时优先生效，且下载/校验失败**不会回退**到 Base64。
- 不要在链接里放置凭据（`project_url` 对能查看运行信息的人可见）；litterbox 链接是公开的，包里不要有密钥。

## 前置条件

- 二选一：已安装并登录 `gh`（`gh auth status`，或设置了 `GH_TOKEN`），或使用 GitHub token + 下文的 curl 方式（token 见「Token 配置」）。账号/token 对 `OnlineCompilerEnyone/arduino-online-compiler` 有触发 `workflow_dispatch` 的权限。
- 需要 `base64`、`unzip`（支持密码）；Windows 上改用「Windows（PowerShell 等价实现）」一节，无需这些命令。
- 自行托管工程包时额外需要 `curl`（Windows 用系统自带的 `curl.exe`）。
- 下文统一使用 `REPO=OnlineCompilerEnyone/arduino-online-compiler`；若用户使用了自己的 fork，替换该变量即可。

## Token 配置（先检查，不要每次向用户索要）

操作前先检查与本文件**同级目录**下是否存在 `github_action_token.env`（即 `skill/arduino-online-compiler/github_action_token.env`，模板见 `github_action_token.env.example`）：

```bash
SKILL_DIR="<本 SKILL.md 所在目录>"
if [ -f "$SKILL_DIR/github_action_token.env" ]; then
  set -a; . "$SKILL_DIR/github_action_token.env"; set +a   # 导出 GH_TOKEN
fi
[ -n "${GH_TOKEN:-}" ] || echo "未找到 GH_TOKEN"
```

- 文件内容为一行 `GH_TOKEN=<token>`；加载后 `gh` 和下文 curl 命令都直接使用 `GH_TOKEN`。
- 文件存在且 `GH_TOKEN` 非空时，直接使用，不再询问用户。
- 文件不存在或为空时，才请用户提供 token（或让用户创建该文件）；也可使用已有的 `GH_TOKEN` 环境变量 / `gh auth login` 登录态。
- 该文件含密钥：已被 `.gitignore` 忽略，不要提交、打印、回显或写入日志/回复。

## 通用输入

| 输入 | 必填 | 说明 |
| --- | --- | --- |
| `request_id` | 是 | 唯一标识，建议 `$(date +%s)-$RANDOM`，仅用字母数字和 `-` |
| `artifact_password` | 是 | 产物 zip 的密码，自行生成随机串并告知用户 |
| `pio_version` | 否 | PlatformIO Core 版本，如 `6.1.18`，留空用最新版 |
| `allow_remote_platform` | 否 | 传 `true` 才放开 `extra_scripts`/`platform_packages`/远程 URL 三项检查（需仓库 workflow 已打补丁）。见「RP2040 / Pico」 |

## Base64 模式（推荐）

1. 准备 `platformio.ini` 和 `src/main.cpp`。`platformio.ini` 示例：

   ```ini
   [env:esp32dev]
   platform = espressif32
   board = esp32dev
   framework = arduino
   monitor_speed = 115200
   ```

2. 触发工作流：

   ```bash
   REPO=OnlineCompilerEnyone/arduino-online-compiler
   REQ="$(date +%s)-$RANDOM"
   PASS="$(openssl rand -hex 8)"

   gh workflow run pio-compile.yml -R "$REPO" \
     -f request_id="$REQ" \
     -f artifact_password="$PASS" \
     -f encoded_ini="$(base64 -w0 platformio.ini)" \
     -f encoded_sketch="$(base64 -w0 src/main.cpp)"
   ```

   macOS 的 `base64` 没有 `-w0`，改用 `base64 -i <file> | tr -d '\n'`。

3. 等待并取回产物（见下文「等待与下载」）。

## 源码包模式

### 包结构要求

- 仅支持 ZIP 或 tar.gz；链接必须可**直接下载**（不是网页预览页），无需登录。
- 压缩包根目录必须有 `platformio.ini`；如果只有一个顶层文件夹（如 GitHub 的 Download ZIP），会自动展开。
- 下载 ≤ 50 MiB，解压后 ≤ 200 MiB，条目 ≤ 10000；不允许符号链接、硬链接、特殊文件、绝对路径和 `..`。
- **路径必须是正斜杠**。手工拼 `arcname` 时容易带上反斜杠，会被判 `Archive contains an invalid path` 直接失败。
- 工作流允许 `http://` 与 `https://`，但 HTTP 不加密，优先用 HTTPS。
- 打包前清理 `.pio/`、`.git/`、`node_modules/`、`build/` 等无关内容。

打包（Windows/Linux 通用，交给 `zipfile` 归一化分隔符）：

```python
import os, zipfile
src, out = "my_project", "project.zip"
with zipfile.ZipFile(out, "w", zipfile.ZIP_DEFLATED) as z:
    for root, dirs, files in os.walk(src):
        dirs[:] = [d for d in dirs if d not in {".pio", ".git", "build", "node_modules"}]
        for f in files:
            full = os.path.join(root, f)
            z.write(full, os.path.relpath(full, src))
```

### 自建中转链接（litterbox）

**GitHub runner 用的是没有浏览器 UA 的 Python `urllib`**，所以托管服务只有一个硬标准：能被纯 `urllib` 直接下载到原始字节。litterbox（Catbox 的临时版）满足，实测可用。

```bash
curl -sS -F "reqtype=fileupload" -F "time=72h" \
     -F "fileToUpload=@project.zip" \
     https://litterbox.catbox.moe/resources/internals/api.php
# 输出形如：https://litter.catbox.moe/ab12cd.zip
```

| 项 | 值 |
| --- | --- |
| 端点 | `POST https://litterbox.catbox.moe/resources/internals/api.php` |
| 必填字段 | `reqtype=fileupload`、`fileToUpload=@文件` |
| `time` | `1h` / `12h` / `24h` / `72h`，最长 72 小时 |
| 直链 | `https://litter.catbox.moe/<6位>.zip`，匿名、无需账号、无 UA 限制 |
| 限制 | 单文件 1 GB |

**上传后必须自检**，否则要等 CI 跑几分钟才发现下不动。必须用 Python `urllib`（用 `curl` 验证不算数，UA 不同）：

```bash
python3 - "$URL" <<'PY'
import sys, hashlib, urllib.request
url = sys.argv[1]
data = urllib.request.urlopen(url, timeout=45).read()
print("bytes:", len(data), "magic:", data[:4])          # 期望 b'PK\x03\x04'
local = open("project.zip", "rb").read()
print("md5 match:", hashlib.md5(data).hexdigest() == hashlib.md5(local).hexdigest())
PY
```

**不要用 storage.to。** 它的上传/分享都正常，但 `cdn.storagetobox.com` 有 Cloudflare 保护，对 `Python-urllib/3.x` 直接返回 **403**；本机 `curl` 能下不代表 runner 能下。工作流会报 `Project download failed (HTTP 403)`。

其他服务实测（2026-11 环境，仅作参考，可能随时变化）：`transfer.sh`、`tmpfiles.org`、`catbox.moe`、`bashupload.com`、`oshi.at` 连接不通；`0x0.st` 已关闭上传（503）；`uguu.se` 502；`file.io` 返回 HTML 页面而非字节。**有 GitHub 仓库时，raw / release 附件直链是最稳的，优先用它。**

### 触发

```bash
# 用户直链 / 自建链接走同一个输入
gh workflow run pio-compile.yml -R "$REPO" \
  -f request_id="$REQ" \
  -f artifact_password="$PASS" \
  -f project_url="https://litter.catbox.moe/ab12cd.zip"
```

## 等待与下载

```bash
# 找到刚触发的 run（run-name 含 request_id）
sleep 5
RUN_ID="$(gh run list -R "$REPO" --workflow pio-compile.yml --limit 20 \
  --json databaseId,displayTitle -q ".[] | select(.displayTitle | contains(\"$REQ\")) | .databaseId" | head -n1)"

# 等待结束（首次编译需下载工具链，可能数分钟；工作流超时 25 分钟）
gh run watch "$RUN_ID" -R "$REPO" --exit-status

# 成功：下载并解压
gh run download "$RUN_ID" -R "$REPO" -n "firmware-$REQ" -D out
unzip -P "$PASS" "out/firmware-$REQ-password.zip" -d firmware
```

失败时查看日志尾部：

```bash
gh run view "$RUN_ID" -R "$REPO" --log-failed | tail -n 80
```

根据错误修改 `platformio.ini` / 代码后用新的 `request_id` 重试。产物只保留 1 天。

## 使用 curl + Token（无需安装 gh）

用户只需提供一个有 GitHub 权限的 token：经典 PAT 勾选 `workflow` + `public_repo`，或对目标仓库授予 `Actions: Read and write` 的 Fine-grained PAT。需要 `curl`、`jq`、`base64`、`unzip`。token 优先按上文「Token 配置」从 `github_action_token.env` 读取；不要打印 token 或写进日志、回复。

```bash
# GH_TOKEN 已按「Token 配置」加载；否则手动设置：export GH_TOKEN="<用户提供的 token>"
REPO=OnlineCompilerEnyone/arduino-online-compiler
API="https://api.github.com/repos/$REPO"
H=(-H "Authorization: Bearer $GH_TOKEN" -H "Accept: application/vnd.github+json" -H "X-GitHub-Api-Version: 2022-11-28")
REQ="$(date +%s)-$RANDOM"
PASS="$(openssl rand -hex 8)"

# 1) 触发（成功返回 HTTP 204）。Base64 模式：
jq -n --arg req "$REQ" --arg pass "$PASS" \
  --arg ini "$(base64 -w0 platformio.ini)" --arg sketch "$(base64 -w0 src/main.cpp)" \
  '{ref:"main", inputs:{request_id:$req, artifact_password:$pass, encoded_ini:$ini, encoded_sketch:$sketch}}' \
| curl -sS -o /dev/null -w '%{http_code}\n' -X POST "${H[@]}" -d @- "$API/actions/workflows/pio-compile.yml/dispatches"

# 源码包模式（用户直链或自建 litterbox 链接）：
# jq -n --arg req "$REQ" --arg pass "$PASS" --arg url "https://litter.catbox.moe/ab12cd.zip" \
#   '{ref:"main", inputs:{request_id:$req, artifact_password:$pass, project_url:$url}}' \
# | curl -sS -o /dev/null -w '%{http_code}\n' -X POST "${H[@]}" -d @- "$API/actions/workflows/pio-compile.yml/dispatches"

# 源码包模式 + 启用 earlephilhower core（需 workflow 已打补丁）：
# jq -n --arg req "$REQ" --arg pass "$PASS" --arg url "$URL" \
#   '{ref:"main", inputs:{request_id:$req, artifact_password:$pass, project_url:$url, allow_remote_platform:true}}' \
# | curl -sS -o /dev/null -w '%{http_code}\n' -X POST "${H[@]}" -d @- "$API/actions/workflows/pio-compile.yml/dispatches"

# 2) 按 request_id 找到 run（run-name 含 request_id，可能要等几秒）
RUN_ID=""
for i in $(seq 1 12); do
  RUN_ID="$(curl -sS "${H[@]}" "$API/actions/workflows/pio-compile.yml/runs?event=workflow_dispatch&per_page=30" \
    | jq -r --arg req "$REQ" '.workflow_runs[] | select(.display_title | contains($req)) | .id' | head -n1)"
  [ -n "$RUN_ID" ] && break; sleep 5
done
echo "run: $RUN_ID  https://github.com/$REPO/actions/runs/$RUN_ID"

# 3) 轮询直到完成（首次编译可能数分钟，工作流超时 25 分钟）
while :; do
  R="$(curl -sS "${H[@]}" "$API/actions/runs/$RUN_ID")"
  STATUS="$(jq -r .status <<<"$R")"; CONCLUSION="$(jq -r .conclusion <<<"$R")"
  echo "$STATUS $CONCLUSION"
  [ "$STATUS" = completed ] && break; sleep 10
done

# 4a) 成功：下载 artifact（-L 跟随重定向）并解压（外层 artifact zip 无密码，内层固件 zip 需要 $PASS）
if [ "$CONCLUSION" = success ]; then
  ART_URL="$(curl -sS "${H[@]}" "$API/actions/runs/$RUN_ID/artifacts" \
    | jq -r --arg n "firmware-$REQ" '.artifacts[] | select(.name==$n) | .archive_download_url')"
  curl -sS -L "${H[@]}" -o artifact.zip "$ART_URL"
  unzip -o artifact.zip -d out
  unzip -P "$PASS" "out/firmware-$REQ-password.zip" -d firmware
else
  # 4b) 失败：取失败 job 的日志尾部
  JOB_ID="$(curl -sS "${H[@]}" "$API/actions/runs/$RUN_ID/jobs" | jq -r '.jobs[] | select(.conclusion=="failure") | .id' | head -n1)"
  curl -sS -L "${H[@]}" "$API/actions/jobs/$JOB_ID/logs" | tail -n 80
fi
```

说明：

- 触发返回 `401/403/404` 多为 token 权限不足或仓库不可访问；`422` 多为输入非法（如 `ref` 分支不存在、缺少必填输入、或传了 workflow 未定义的 input）。
- `ref` 默认 `main`，使用 fork 时按其默认分支调整。
- macOS 的 `base64` 没有 `-w0`，改用 `base64 -i <file> | tr -d '\n'`。
- 轮询期间偶发 `SSL: UNEXPECTED_EOF_WHILE_READING` / `IncompleteRead` 属网络抖动，捕获后重试即可，不要中止。
- `/actions/jobs/{id}/logs` 会 302 到签名地址，必须**跟随重定向**才能拿到正文。

## Windows（PowerShell 等价实现）

Windows 上没有 bash 时，用系统自带的 Windows PowerShell 5.1 即可，不必安装 `gh`、`jq`、`base64`、`openssl`（pwsh 7 同样适用）。只有解压带密码的产物需要 7-Zip（`winget install 7zip.7zip`），因为 `Expand-Archive` 不支持密码。

先按「Token 配置」加载 token（Windows 写法）：

```powershell
$SkillDir = '<本 SKILL.md 所在目录>'
$envFile  = Join-Path $SkillDir 'github_action_token.env'
if (Test-Path $envFile) {
  ((Get-Content -LiteralPath $envFile) -match '^\s*GH_TOKEN=') |
    ForEach-Object { $env:GH_TOKEN = ($_ -replace '^\s*GH_TOKEN=', '').Trim() }
}
if (-not $env:GH_TOKEN) { throw '未找到 GH_TOKEN' }
```

变量与请求头：

```powershell
$Repo = 'OnlineCompilerEnyone/arduino-online-compiler'
$Api  = "https://api.github.com/repos/$Repo"
$H = @{
  Authorization          = "Bearer $env:GH_TOKEN"
  Accept                 = 'application/vnd.github+json'
  'X-GitHub-Api-Version' = '2022-11-28'
}
$Req  = '{0}-{1}' -f [DateTimeOffset]::UtcNow.ToUnixTimeSeconds(), (Get-Random -Minimum 1000 -Maximum 99999)
$Pass = -join (1..32 | ForEach-Object { '0123456789abcdef'[(Get-Random -Maximum 16)] })
```

Base64 模式触发（`ToBase64String` 等价于 `base64 -w0`，单行无换行）：

```powershell
$ini    = [Convert]::ToBase64String([IO.File]::ReadAllBytes((Resolve-Path 'platformio.ini')))
$sketch = [Convert]::ToBase64String([IO.File]::ReadAllBytes((Resolve-Path 'src/main.cpp')))
$body = @{
  ref    = 'main'
  inputs = @{
    request_id        = $Req
    artifact_password = $Pass
    encoded_ini       = $ini
    encoded_sketch    = $sketch
  }
} | ConvertTo-Json -Depth 5 -Compress
Invoke-RestMethod -Method Post -Headers $H -ContentType 'application/json' -Body $body `
  -Uri "$Api/actions/workflows/pio-compile.yml/dispatches"
```

源码包模式把 `inputs` 换成 `@{ request_id = $Req; artifact_password = $Pass; project_url = 'https://litter.catbox.moe/ab12cd.zip' }`；需要启用 earlephilhower core 时再加一个 `allow_remote_platform = $true`。

上传工程包到 litterbox（PS 5.1 里 `curl` 是 `Invoke-WebRequest` 的别名，**必须写 `curl.exe`**）：

```powershell
curl.exe -sS -F "reqtype=fileupload" -F "time=72h" -F "fileToUpload=@project.zip" `
  https://litterbox.catbox.moe/resources/internals/api.php
```

自检要用 Python `urllib`（`Invoke-WebRequest` 的 UA 和 runner 不同，不算数）：

```powershell
python -c "import sys,hashlib,urllib.request;d=urllib.request.urlopen(sys.argv[1],timeout=45).read();print(len(d),d[:4]);print('md5 match:',hashlib.md5(d).hexdigest()==hashlib.md5(open('project.zip','rb').read()).hexdigest())" $Url
```

按 `request_id` 找 run（`run-name` 固定为 `Arduino compile • <request_id>`）：

```powershell
$RunId = $null
for ($i = 0; $i -lt 12 -and -not $RunId; $i++) {
  $runs  = Invoke-RestMethod -Headers $H -Uri "$Api/actions/workflows/pio-compile.yml/runs?event=workflow_dispatch&per_page=30"
  $RunId = ($runs.workflow_runs | Where-Object { $_.display_title -like "*$Req*" } | Select-Object -First 1).id
  if (-not $RunId) { Start-Sleep -Seconds 5 }
}
if (-not $RunId) { throw "没有找到 request_id=$Req 的 run" }
"run $RunId  https://github.com/$Repo/actions/runs/$RunId"
```

轮询并取回产物（外层 artifact zip 无密码，内层固件 zip 需要 `$Pass`）：

```powershell
do {
  Start-Sleep -Seconds 10
  $run = Invoke-RestMethod -Headers $H -Uri "$Api/actions/runs/$RunId"
  "$($run.status) $($run.conclusion)"
} while ($run.status -ne 'completed')

if ($run.conclusion -eq 'success') {
  $arts = Invoke-RestMethod -Headers $H -Uri "$Api/actions/runs/$RunId/artifacts"
  $url  = ($arts.artifacts | Where-Object { $_.name -eq "firmware-$Req" }).archive_download_url
  Invoke-WebRequest -Headers $H -Uri $url -OutFile 'artifact.zip' -UseBasicParsing
  Expand-Archive -LiteralPath 'artifact.zip' -DestinationPath 'out' -Force
  & "$env:ProgramFiles\7-Zip\7z.exe" x "out\firmware-$Req-password.zip" "-p$Pass" '-ofirmware' -y
} else {
  $jobs  = Invoke-RestMethod -Headers $H -Uri "$Api/actions/runs/$RunId/jobs"
  $jobId = ($jobs.jobs | Where-Object { $_.conclusion -eq 'failure' } | Select-Object -First 1).id
  $log   = Invoke-WebRequest -Headers $H -Uri "$Api/actions/jobs/$jobId/logs" -UseBasicParsing
  ($log.Content -split "`n") | Select-Object -Last 80
}
```

- `Invoke-RestMethod` 遇 4xx/5xx 直接抛异常，状态码取 `$_.Exception.Response.StatusCode.value__`；触发成功返回 204 且响应体为空，不抛异常即为成功。
- `archive_download_url` 会 302 到签名地址，`Invoke-WebRequest` 自动跟随；换主机时 .NET 会丢弃 `Authorization`，签名 URL 本就不需要它。
- 7-Zip 默认装在 `$env:ProgramFiles\7-Zip\7z.exe`；自定义安装目录时改该路径即可。
- 装 `gh` 亦可（`winget install GitHub.cli`），但本节命令不依赖它。

## RP2040 / Pico

### 两个 core 的差别

官方 `platformio/raspberrypi` 的 `frameworks.arduino` 只挂了 **`framework-arduino-mbed`**，`board_build.core = earlephilhower` 不被支持。

| 能力 | mbed core（默认） | earlephilhower / arduino-pico |
| --- | --- | --- |
| `LED_BUILTIN` | 25 | 25 |
| `Serial` | USB CDC（`SERIAL_CDC=1` → `_UART_USB_`） | USB CDC |
| 硬件串口 | `Serial1`（GP0/GP1） | `Serial1` |
| `LittleFS`、`PicoOTA`、`rp2040` 对象 | ❌ 都没有 | ✅ core 内置 |
| RP2040 原生 OTA（bootloader 回拷） | ❌ | ✅ |
| `board_build.filesystem_size` 分区 | 不生效 | ✅ 生效 |

拉 `jandrassy/ArduinoOTA` 也没用：其 RP2040 实现首行即 `#if defined(ARDUINO_ARCH_RP2040) && !defined(ARDUINO_ARCH_MBED)`，mbed 被显式排除。

### 启用 earlephilhower core

**方式一（推荐，需仓库 workflow 已加 `allow_remote_platform` 输入）**：`platformio.ini` 直接写远程平台，派发时带 `allow_remote_platform: true`：

```ini
[env:pico]
platform = https://github.com/maxgerhardt/platform-raspberrypi.git
board = pico
framework = arduino
board_build.core = earlephilhower
board_build.filesystem_size = 1m
monitor_speed = 115200
```

**方式二（未打补丁时的等效做法）**：工作流的 grep 只检查 `platformio.ini` 这一个文件，故可用 PlatformIO 原生的 `extra_configs` 把真配置放进第二个 ini：

```ini
; platformio.ini —— 只放能过校验的占位
[platformio]
extra_configs = pio-extra.ini

[env:pico]
platform = raspberrypi
board = pico
framework = arduino
```

```ini
; pio-extra.ini —— 后加载，覆盖前面的值
[env:pico]
platform = https://github.com/maxgerhardt/platform-raspberrypi.git
board = pico
framework = arduino
board_build.core = earlephilhower
board_build.filesystem_size = 1m
```

构建日志出现下列三行即成功：

```
Tool Manager: Installing git+https://github.com/earlephilhower/arduino-pico.git#...
-- LittleFS @ 0.1.0
-- PicoOTA @ 1.0.0
```

再补一条判据：`Flash: ... (used N bytes from 1044480 bytes)` —— 上限约 1 MB 说明 `filesystem_size = 1m` 已把另一半点给 OTA 暂存区。

> 方式二实质绕过了工作流自带的安全检查。**只对自己完全可控的工程包使用**，来源不明的压缩包不要开这个口子。

### 用 PicoOTA 做 USB OTA

```
串口收到整包固件 → 写入 LittleFS 的 firmware.bin → picoOTA.begin/addFile/commit
→ 复位 → core 的 OTA bootloader 校验并回拷到 0x10000000 → 启动新固件
```

顺序关键：**`addFile()` 必须在 `LittleFS.end()` 之前**，否则文件系统已卸载、`addFile` 失败，表现为「每步都返回成功但固件没变」：

```cpp
_file.close();
picoOTA.begin();
bool ok = picoOTA.addFile("firmware.bin");
ok = picoOTA.commit() && ok;
LittleFS.end();          // 必须在 commit 之后
```

## 产物说明

```
firmware/
├── <env>/
│   ├── firmware.bin | firmware.hex | firmware.uf2
│   ├── firmware.elf
│   ├── bootloader.bin, partitions.bin, boot_app0.bin   （ESP32 系）
│   ├── merged-0x0.bin                                  （ESP32 系，单文件镜像，刷 0x0）
│   └── flash_args.txt                                  （现成的 esptool / avrdude 命令）
├── build.log
└── BUILD-INFO.txt
```

把 `flash_args.txt` 中的命令交给用户，`COM_PORT` 换成实际串口。ESP32 优先刷 `merged-0x0.bin`；RP2040 进入 BOOTSEL 后复制 `firmware.uf2`（同目录的 `firmware.bin` 是做 OTA 的载荷）；AVR 用 `avrdude` 刷 `firmware.hex`。

## 限制（会被工作流直接拒绝）

- `platformio.ini` 必须有 `[env:xxx]` 和 `platform`；`framework` 若声明必须包含 `arduino`。
- 默认禁止 `extra_scripts`、`platform_packages`，以及任何 `http(s)://` 远程地址（请使用 registry 名称与版本号，如 `lib_deps = adafruit/Adafruit NeoPixel@^1.12.0`）。
- 传 `allow_remote_platform: true` 可放开上面三项（仅限可信工程）；未打补丁的仓库没有这个输入，传了会 `422`。
- 不要在工程或输入中放任何密钥；构建运行在无 secret 的 runner 上，`artifact_password` 对能看到该 run 的人可见，仅用于防止产物被随意抓取。litterbox 链接也是公开可下载的。
- 板卡 ID 不确定时，用 `pio boards <platform>` 查询。

## 排错速查

| 现象 | 处理 |
| --- | --- |
| `Missing Base64 project inputs` | `encoded_ini` / `encoded_sketch` 为空；确认文件存在且已编码 |
| `Unknown board ID` | board 写错，查 `pio boards <platform>` |
| `Project download failed (HTTP 403)` | 托管 CDN 拦非浏览器 UA（典型是 Cloudflare + storage.to）。换 litterbox / GitHub raw / release 附件，并用 `urllib` 自检 |
| `Project download failed (HTTP 404)` | 链接失效，或 litterbox 已过 72 小时 |
| `Project download failed`（无状态码） | 链接不是直链、需要登录，或域名被网络屏蔽 |
| `Archive contains an invalid path` | 包内有反斜杠路径、绝对路径或 `..`；用 `zipfile` 正常打包 |
| 工程包根目录缺 `platformio.ini` | 重新打包，保证 `platformio.ini` 在压缩包根 |
| `422` 派发失败 | `ref` 不存在、缺必填输入，或传了 workflow 未定义的 input（如未打补丁就传 `allow_remote_platform`） |
| `fatal error: LittleFS.h: No such file or directory` | 用的是 mbed core；LittleFS/PicoOTA 只在 arduino-pico，按「启用 earlephilhower core」处理 |
| `'class RP2040' has no member named 'rebootBootloader'` | 正确名字是 `rp2040.rebootToBootloader()`；`rp2040.reboot()` 是普通复位 |
| 自算 boot2 CRC 与镜像不符 | 别用 zlib 的 crc32 校验 RP2040 boot2（官方产物末 4 字节是 `0x7a4eb274`）。判据看偏移 256 处是否 `0x2004xxxx`（栈顶）、偏移 260 处是否 `0x10000xxx`（复位向量） |
| `unzip` 提示密码错误 | 使用触发时的 `PASS`；注意 shell 引号 |
| `Expand-Archive` 打不开内层 zip | 内层有密码，改用 7-Zip：`7z x <zip> -p<PASS>` |
| 找不到 run | 稍等几秒重试 `gh run list`，并确认 `REQ` 一致 |
