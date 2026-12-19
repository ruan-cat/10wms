# `wms-frontend`

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/ruan-cat/10wms)

请点击此链接：

- [云端网站](https://01s-10wms-frontend-docs.ruancat6312.top/)
- [本地文件](./src/index.md)

## 代码格式化

保存时由工作区 Oxc 格式化，Markdown 另由 rumdl 按 MD089 补中英文和数字间距。命令行、提交钩子和同仓 PR 写回共用根 `.oxfmtrc.json` 与 `.rumdl.toml`。

```bash
pnpm format
```

## bug

vitest 反向代理。失效。

- https://github.com/vitest-dev/vitest/discussions/5637

根目录的 `pnpm format` 覆盖主项目和旧项目。框架参考副本、图标分发包和 WASM 预编译资源保留原样。
