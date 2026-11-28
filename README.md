# 手機探頭（echo-probe）

把閒置的手機當成心臟超音波模擬器的 TTE 探頭：手機怎麼轉，模擬器裡的探頭就怎麼轉。

- `index.html`：手機開的探頭頁。讀取手機方向感測（陀螺儀），用 WebRTC 點對點傳給電腦上的模擬器；也有平移按鈕與「歸零」。
- `bridge.html`：連線小視窗。在 claude.ai 裡開模擬器時，網頁不能直接連線，由這個小視窗負責連手機並轉送資料。

網址：<https://randy-zhan.github.io/echo-probe/>（由模擬器的「📱 手機探頭」視窗產生 QR code，掃描即可，不需要手動輸入）。

## 隱私

- 只傳送手機的方向（四元數）與平移量，沒有影像、聲音、位置或任何個人資料。
- 配對時經過免費的 PeerJS 配對伺服器（0.peerjs.com）交換連線資訊；連上後資料直接在手機與電腦之間傳送。

## 授權

- 本 repo 的程式：MIT License（見 LICENSE）。
- 內嵌的 [PeerJS](https://peerjs.com) 1.5.4：MIT License，© 2015 Michelle Bu and Eric Zhang。
