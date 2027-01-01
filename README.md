# 史鑑六卷（公開備份）

中二中國歷史 · 上考溫習的單文件 HTML 備份。

**正式網站：<https://zengkinming-a11y.github.io/>**

## 倉庫定位

- 本倉庫只作公開備份，**不自動部署**。
- 正式網站由 [zengkinming-a11y.github.io](https://github.com/zengkinming-a11y/zengkinming-a11y.github.io) 倉庫發布。
- `index.html` 是完整單頁應用，可下載後用瀏覽器開啟。

## 文件說明

```text
.
├── index.html                 # 備份的單頁應用
└── .github/workflows/
    └── pages.yml              # 手動說明流程，不部署網站
```

## 更新與核對

更新備份時，應先確認正式版本的 SHA-256，再核對本倉庫的 `index.html`，避免把不同版本誤當成同一份文件：

```bash
sha256sum index.html
```

macOS 可使用 `shasum -a 256 index.html`。

## English

This repository is a public backup only. The production site is published from the `zengkinming-a11y.github.io` repository.

KinMing × GPT6.3 Astra 製作
