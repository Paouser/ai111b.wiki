<h1>程式專案+報告</h1>
<h2>語言處理 韓文轉中文</h2>
原理

```
Google Translate API是一個機器翻譯服務，它基於機器學習技術來實現翻譯功能。
該API利用大量的文本資料和神經網絡模型，通過自動學習翻譯模式和語言規則，將一種語言的文本翻譯成另一種語言。

在使用Google Translate API進行韓文到中文翻譯時，程式碼中的translate_text函數將韓文文本作為輸入，並指定目標語言為中文。
然後，通過發送HTTP請求到Google Translate API的端點，將相應的請求參數（如API金鑰、源語言和目標語言）以及欲翻譯的文本內容傳遞給API。

Google Translate API接收到請求後，使用內部的機器學習模型來分析輸入的韓文文本，並生成對應的中文翻譯。
翻譯結果通過HTTP響應返回給程式碼，並在程式碼中提取和顯示翻譯後的中文文本。

機器翻譯的原理是基於大量的訓練數據和模型，它學習不同語言之間的語法、詞彙和語義的對應關係，從而實現自動翻譯。
Google Translate API的運作方式是基於這一原理，並且通過Google強大的計算資源和機器學習算法，提供了高質量和準確的翻譯服務。
```

<h2>Code 參考至ChatGPT 並理解程式碼</h2>
<h2>未執行的原因是Google Translate API金鑰需要付費申請</h2>

```
import requests

def translate_text(text, target_lang):
    api_key = "YOUR_API_KEY"  # 請將YOUR_API_KEY替換為你自己的API金鑰
    url = "https://translation.googleapis.com/language/translate/v2"
    params = {
        "key": api_key,
        "source": "ko",
        "target": target_lang,
        "q": text
    }
    response = requests.get(url, params=params)
    if response.status_code == 200:
        translated_text = response.json()["data"]["translations"][0]["translatedText"]
        return translated_text
    else:
        return None

# 使用範例
korean_text = "안녕하세요, 어떻게 지내세요?"
translated_text = translate_text(korean_text, "zh-TW")  # 翻譯成繁體中文，你也可以使用其他目標語言代碼
if translated_text:
    print("原文:", korean_text)
    print("翻譯:", translated_text)
else:
    print("翻譯失敗")
```

<h2>以下是如何申請Google Translate API金鑰</h2>

```
前往Google Cloud平台的網站：[https://cloud.google.com/](https://cloud.google.com/%E3%80%82)

點擊右上角的"Console"按鈕，以進入Google Cloud控制台。

如果你尚未登錄，請使用你的Google帳戶登錄。

在控制台的頂部選單中，點擊"選擇專案"下拉選單，或點擊"新建專案"按鈕以創建一個新專案。如果你已有現有的專案，請選擇該專案。

點擊控制台頂部選單中的"導覽選單"圖標（通常是三條橫線或應用程序圖標），展開導覽菜單。

在導覽菜單中，找到"API和服務"並點擊。

在API和服務頁面中，點擊"API和服務庫"。

在API和服務庫頁面中，使用搜索框搜尋"Google Translate API"。

點擊搜索結果中的"Google Translate API"。

在Google Translate API頁面中，點擊"啟用"以啟用該API。

完成啟用後，點擊左側導覽菜單中的"憑證"。

在憑證頁面中，點擊"建立憑證"按鈕，然後選擇"API金鑰"。

API金鑰將被創建並顯示在屏幕上。複製這個金鑰並保存好，以便在程式碼中使用。
```

<h2>小提醒</h2>
<h3>請確保保密你的API金鑰，不要將其分享給他人，以避免濫用和不必要的費用。</h3>
