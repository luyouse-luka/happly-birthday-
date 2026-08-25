# 字体来源与许可

| 文件 | 字体 | 许可 | 来源 |
|---|---|---|---|
| `dancing-script.woff2` | Dancing Script | SIL OFL 1.1 | Google Fonts |
| `lxgw-wenkai-first.woff2`<br>`lxgw-wenkai-full.woff2` | 霞鹜文楷 LXGW WenKai v1.522 | SIL OFL 1.1 | https://github.com/lxgw/LxgwWenKai |

两份 LXGW 都是原字体的**子集**，非完整字体：

- `-first`：仅当前 `src/config.js` 文案与界面用到的字（185 字符 / 汉字 69，24KB），
  由 `style.css` 里的 `unicode-range` 精确圈定，首屏只下这一份
- `-full`：GB2312 全部汉字 + 常用标点（6942 字符，1.5MB），
  仅当出现 `-first` 未覆盖的字时才由浏览器按需拉取

**改了 `config.js` 文案后**，新字若不在 `-first` 里会走 `-full`（体验正常，只是多下 1.5MB）。
要重新收紧首屏子集，用 `pyftsubset` 按新文案重生成 `-first` 并同步更新 `style.css` 的 `unicode-range`。

SIL OFL 允许自由使用、修改、再分发（含子集化），要求保留版权声明，见 `LXGWWenKai-OFL.txt`。
