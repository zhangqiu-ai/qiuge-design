---
title: "Morphglass：把多個桌面視窗靠攏排列"
kind: product
product: Morphglass
author: David Oti（@iamdavidoti）
platforms: [macos]
tags: [navigation, visual, feedback]
source: https://x.com/iamdavidoti/status/2138235111103770871
date: 2027-01-02
published_at: 2026-12-30T11:25:51+00:00
missing: ["吸附觸發距離、鍵盤操作及多螢幕行為未測"]
---

## 問題

同一工作需要同時參照文件與其他視窗時，手動調整大小與位置會打斷工作脈絡。

## 做法

![原始視窗](01-window.jpg)
*桌面上文件視窗與一個深色清單視窗分開放置。*

![靠近的視窗](02-position.jpg)
*兩個視窗靠近時，邊緣附近出現亮色輪廓。*

![右側堆疊](03-adjacent.jpg)
*清單與圖片視窗上下相鄰，左側保留文件。*

![完成排列](04-arranged.jpg)
*文件占左側較大區域，右側上下兩個視窗貼齊排列。*

作者以[影片](https://x.com/iamdavidoti/status/2138235111103770871)展示多視窗靠攏與重排；Kubai 在[分享帖](https://x.com/Kubai087/status/2138503330024554592)引用。影片呈現位置變化，未說明吸附距離與所有鍵盤操作。

## 為什麼有效（推論）

可見的邊緣回饋可能幫助使用者預判排列位置；保留主視窗與輔助視窗的相鄰關係，可能減少來回切換。

## 借鑑要點

- **適合**：桌面多視窗並排參照。
- **不適合**：小螢幕或需要自由重疊的任務強制吸附。
- **移植時注意**：提供取消與還原方式，測試不同視窗最小尺寸和多螢幕。素材見 [核對紀錄](evidence-2027-01-02.json)。

