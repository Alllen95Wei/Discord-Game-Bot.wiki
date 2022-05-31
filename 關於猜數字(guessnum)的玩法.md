Discord Game Bot目前只提供「猜數字遊戲」(guessnum)。
因此，在此處解釋猜數字的玩法。
# 玩法
1. 首先，在任何有Allen Game Bot的文字頻道輸入指令：`ag!guessnum`(或`ag!gn`)
2. 機器人會自動產生隨機的4位數，然後傳送一則如下的訊息：\
![image](https://user-images.githubusercontent.com/49893966/171177894-01b5d6ab-70e9-4ad9-a02a-71073adc11d0.png)
3. 接著，只要在該頻道輸入你想要猜的4位數，機器人即會自行回傳結果，如下：\
![image](https://user-images.githubusercontent.com/49893966/171177975-69d7b7b3-4694-4abf-b336-4288e6a38582.png)
4. 當你輸入的答案完全正確，機器人會回傳如下的訊息：\
![image](https://user-images.githubusercontent.com/49893966/171178617-78a38e90-a250-4e63-b037-6ee5d800c6b3.png)
## 關於「結果」的判讀
當你進行猜測後，機器人即會回傳結果。而結果的圖示各自的意義如下：
* 🟢：該數字**完全正確**(數值、位置皆正確)
* 🟡：該數字的**位置錯誤**(數值正確、位置錯誤)
* 🔴：該數字**並未出現在答案中**(數值、位置皆錯誤)

以下方的範例做解釋：\
![image](https://user-images.githubusercontent.com/49893966/170849344-7472bb7a-0525-4e3c-9706-67a04839e639.png)\
輸入`6279`，得到的結果為🟢🟡🔴🔴，代表：
* `6`完全正確，不須更動
* `2`位置錯誤，下次猜測時只需更改位置
* `7`、`9`沒有在答案中，下次猜測時不需再考慮
