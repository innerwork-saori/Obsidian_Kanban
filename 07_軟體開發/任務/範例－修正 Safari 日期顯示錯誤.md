---
status: 審查中
類型: Bug
負責人: 阿明
優先: 高
里程碑: "[[範例－v1.0 正式上線]]"
截止日: 2027-01-08
PR: https://github.com/你的帳號/你的專案/pull/42
---

## 要做什麼（一句話）
Safari 上建立日期顯示 Invalid Date。

## 做法／筆記
原因是 `new Date("2027-01-05 10:00")` 在 Safari 不支援空白分隔，改用 ISO 格式。
詳見 [[範例－Safari 解析日期回傳 Invalid Date]]。
