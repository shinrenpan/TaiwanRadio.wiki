# 2.0.0
### Open source
- 開源 https://github.com/shinrenpan/TaiwanRadio

### 廣告
- 移除自動播放廣告, 改為讓使用者自己點擊顯示廣告.

### UI 調整
- 移除 UIRefreshControl 機制, 有一個討厭的 [bug][1].
- 移除回報機制, 有問題請至 issue 提單.

# 1.1.3
### Bugs fixed
- 修正 LeanCloud 超過 100 筆的 limit 限制.


# 1.1.2
### 線控播放
- 新增透過耳機線控播放 / 暫停歌曲.

### 來電中斷
- 來電中斷音樂, 將在來電後自動恢復.
- 其他中斷情況, 使用者必須手動播放.

### 廣告
- 後台新增廣告 delay 機制, 點擊播放後廣告將不再每次出現, 而是有時間限制.


# 1.1.1
### 新增 cloudCode 機制
- 可在後台設置是否使用 clodeCode 當做 api.
- UI 調整: 異常電台 UILabel 改為紅色.


# 1.1
### 修正電台無法播放
- 修正 hichannel api 改變造成無法播放.

### 支援內建倒數停止播放功能
- 支援內建計時器停止播放, 使用步驟: 時鐘 -> 計時器 -> 當計時結束 (選擇停止播放).

### 新增收藏 Tab
- 在電台 Tab 可左滑加入收藏 / 取消收藏.
- 在收藏 Tab 可左滑加入移除收藏.

### 新增設定 Tab
- 可一鍵暫停 / 回復播放.
- 新增回報機制, 可回報問題或建議.

### 廣告變更
- 移除條狀 banner, 使用 iAd, admob 全頁廣告.


[1]: http://stackoverflow.com/questions/22273600/uirefreshcontrol-bug-after-entering-foreground "bug"