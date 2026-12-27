# 校验与使用独立模板

[English](#english) · [模板清单](README.md)

```mermaid
flowchart LR
    file["下载文稿 · .sld"] --> valid{"核对 SHA-256"}
    valid -->|一致| edit["打开副本 · 换稿"] --> check["重开并试播"]
    valid -->|不一致| stop["停止打开"]
```

1. 从清单进入模板目录。先看兼容版本和 `CREDITS.md`，再选择中文（`-zh.sld`）或英文（`-en.sld`）文稿。没有对应文件就不要用封面或其他格式代替。
2. 在 Mac 的“终端”输入 `shasum -a 256`，加一个空格，把下载的文稿拖入窗口，按回车键。将开头的 64 位十六进制字符与同一版本目录中 `SHA256SUMS` **同名文件**那一行逐位比对。缺少记录或不一致时不要打开。
3. 保留原件，用 Slide Studio 打开副本。替换示例文案、图片和数据；修改图表工作表后，也要核对标题和正文中的数字。
4. 保存后重新打开副本，检查字体、裁切和放映效果。分享前检查讲者备注、署名和嵌入素材，移除私人内容。

校验值只能帮助你核对文件内容，不能证明你有权再分发。[查看出处与许可](CREDITS.md)

## English

1. Open the template folder from the [catalog](README.md#english). Check compatibility and read `CREDITS.md`. Choose the Chinese (`-zh.sld`) or English (`-en.sld`) presentation. A cover image is not a substitute for a missing file.
2. In Terminal on your Mac, type `shasum -a 256` followed by a space. Drag the downloaded file into the window and press Return. Compare all 64 hexadecimal characters with the entry for **that exact filename** in `SHA256SUMS` from the same revision. If the entry is missing or the values differ, do not open the file.
3. Keep the original and open a copy in Slide Studio. Replace sample text, images and data. After editing a chart worksheet, check any figures quoted in headings and body text.
4. Save and reopen the copy. Check fonts, cropping and playback. Review speaker notes, credits and embedded assets for private information before sharing.

A checksum verifies file contents, not redistribution rights. [Check credits and permissions](CREDITS.md#english)
