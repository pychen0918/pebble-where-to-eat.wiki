Welcome to the pebble-where-to-eat wiki!

歡迎來到本專案維基，這邊我會記錄此App的設計概念及控制流程。希望可以幫助讀者（以及幾個月後的我）更快了解程式碼。

整個程式由數個Window組成：
* Main window: 顯示主要的三個選項：隨機挑選餐廳、列出所有餐廳、設定
* List window: 顯示餐廳列表
* Result window: 顯示隨機挑選餐廳的結果，同時也用來顯示錯誤訊息
* Setting window: 顯示主要的幾個設定選項：距離、餐廳類型、只尋找營業中店家
* Setting sub window: 顯示各設定選項下的子項目，比如四種距離選項：500m, 1km, 5km, 10km。所有設定選項皆共用此window
* Waiting window: 包含一個動畫的等待視窗，告知使用者現在正在上網搜尋資料
* Detail window: 顯示餐廳詳細資料使用。當使用者選擇一個餐廳名稱後，可以再查詢關於它的詳細資訊

餐廳資料是透過Google Place API查詢得知，該API會回傳最多20筆資料，每此查詢後我們會將它暫存起來。
我們會在下面幾種情況向Google送出查詢：
- 使用者進入Main window並按下"隨機挑選"，並且此時我們並沒有已經暫存起來的餐廳資料，或是資料已經過期。結果會以Result window顯示。
- 使用者進入Main window並按下"列出餐廳"，並且此時我們並沒有已經暫存起來的餐廳資料，或是資料已經過期。結果會以List window顯示。

餐廳詳細資料則是透過Google Place Details API查詢，該API會回傳某一指定餐廳的地址電話等詳細資訊。我們也會將此查詢結果與餐廳暫存資料關聯起來，供後續查詢使用。
我們會在下面幾種情況向Google送出查詢：
- 使用者在List window中，選擇一家餐廳並按下按鈕。結果會以Detail window顯示。
- 使用者在Result window顯示一家餐廳名稱時按下按鈕。結果會以Detail window顯示。

查詢的命令透過藍芽發送至手機端，並透過預先寫好的javascript處理，送出https要求至Google。Google的回應會以JSON格式回傳至手機，手機處理後再發送給Pebble。

查詢命令發送後，Pebble會顯示Waiting window並等待Google回應。Pebble收到回應後會呼叫callback處理訊息，此時根據先前查詢的內容，顯示對應的List、Result或Detail window。

整體的流程圖如下：

