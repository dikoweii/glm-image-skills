# 案例 03 · 林冲棒打洪教头（打斗样片 · 高强度）

按 [打斗样片 SOP](../../references/fight-sample-sop.md) 做的一条 15 秒打斗样片：小云雀 Seedream 5.5 出定妆与关键帧，apiz MiniMax-H3 R2V 一条成片。用户验收通过。

![关键帧定稿](storyboard-keyframes.jpg)

![成片抽帧](final-frames.jpg)

## 参数

| 项 | 值 |
|---|---|
| 时长 / 画幅 / 分辨率 | 15 秒 · 3:4 · 480p |
| 速度档 / 强度 | 极速版 · 高强度：8 次交锋、22 微动作、8 个镜头、起手 0.15 秒内、慢动作仅扫中胫骨一记 |
| 结构骨架 | 双人攻防 |
| 时间块 | 0-2 / 2-4 / 4-7 / 7-9 / 9-12 / 12-15 秒，每块 1 张关键帧 |
| 定妆 | 2 张（林冲、洪教头），Seedream 5.5，`--ratio 5` |
| 关键帧 | 6 张，Seedream 5.5，参考图 = 画风图 + 两张定妆 |
| 视频 | `minimax/h3` R2V，6 图 15 秒 480p，实扣 194 分（15×12 + Context 7 + 第 6 张图 7） |
| 花费 | 小云雀 44 分（10 张）、apiz 194 分 |

## 流程

1. **创作卡与动作设计**：按 SOP 第二节完成通用动作设计表（见 `episode.json` 的 `design`），选「双人攻防」骨架，排交锋链。
2. **三档方案送审**：强度未指定时三档各出一套完整提示词并附数值自检，选定高强度。
3. **定妆**：两个人物各出一张定妆全身像，核对单人全身、没有该场不该有的道具、造型符合人物设定。
4. **关键帧**：画风图 + 两张定妆当参考，6 张并行提交；逐张客观核对人数、兵器数、衣服与左右位置，再交用户审图。
5. **视频**：6 帧上传 apiz → H3 R2V 一条成片 → 下载。
6. **体检与交付**：CFR 归一化 → 时间戳体检 → 逐秒抽帧 + 快速动作段每半秒抽帧核对 → 交付。

## 命令

```bash
# 定妆（参考图只有画风图）
pippit-tool-cli generate-image --prompt "$(cat prompts/dz-linchong.txt)" --model "Seedream 5.5" \
  --ratio 5 --generate-image-count 1 --image style-ref.png --source zcode

# 关键帧（参考图顺序：画风图、林冲定妆、洪教头定妆）
pippit-tool-cli generate-image --prompt "$(cat prompts/kf-1.txt)" --model "Seedream 5.5" \
  --ratio 5 --generate-image-count 1 \
  --image style-ref.png --image dz-linchong.png --image dz-hongjiaotou.png --source zcode

# 取图（每 10 秒一次，--download-dir 每次必带；先看 error_message 再看 completed）
pippit-tool-cli query-result --thread-id <T> --run-id <R> --download-dir <dir>

# 视频
apiz upload kf-1.png --content-type image/png        # 6 张逐张上传，取 public_url
apiz generate r2v --model minimax/h3 --params "$(cat r2v-params.json)" > task.json
apiz tasks get <task_id>
```

## 文件

| 文件 | 内容 |
|---|---|
| `episode.json` | 结构化全案：story、fight 数值、通用动作设计表、人物造型、提示词各段、6 帧画面段、视频时间块 |
| `prompts/dz-*.txt` | 两张定妆实际提交的提示词全文 |
| `prompts/kf-1..6.txt` | 6 张关键帧实际提交的提示词全文 |
| `prompts/video-h3.txt` | H3 视频提示词全文 |
| `r2v-params.json` | H3 提交参数（CDN 地址用文件名占位） |
| `style-ref.png`、`dz-*.png`、`kf-*.png` | 画风图、定妆、关键帧定稿 |
| `storyboard-keyframes.jpg`、`final-frames.jpg` | 关键帧一览、成片抽帧 |

## 成片核对

- 技术：480×640、30 帧/秒、15.13 秒；帧距异常 0，音频间距异常 0，负时间戳包 0。
- 内容：六个节拍按时间轴出现——0 秒劈与架 → 扫与戳 → 砸地、扫腿、跃过 → 退到石阶边、直戳与下潜 → 贴地特写扫中胫骨 → 倒地棒脱手 → 棒尖压棒收势；两人的衣服与左右位置全程一致。
- MP4 不随仓库分发；成片在 `水浒-棒打洪教头\.sd\样片-林冲棒打洪教头-高强度打斗样片15s-480P.mp4`。
