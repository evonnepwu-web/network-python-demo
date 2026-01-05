# Flask 應用程式開發計畫 (第一次flask.md)

## 目標
建立一個基於 Python Flask 的簡單 HTTP 網頁應用程式。

## 需求規格
1.  **套件管理**: 使用現有的 `venv` 虛擬環境並安裝 `flask` 套件。
2.  **功能實作**: 
    - 建立 HTTP Server。
    - 設定路由 `/about-me`。
    - 訪問時回傳文字：「證偉會影分身」。
3.  **運行設定**: 服務運行於 `localhost` 的 `8080` port。

## 預計執行步驟

### 1. 安裝 Flask
更新 `requirements.txt` 並安裝依賴：
```text
Flask
```
執行指令：
```bash
pip install -r requirements.txt
```

### 2. 撰寫應用程式代碼
修改 `main.py` 如下：

```python
from flask import Flask

app = Flask(__name__)

@app.route('/about-me')
def about_me():
    return "證偉會影分身"

if __name__ == '__main__':
    # 設定 port=8080
    # host='0.0.0.0' 可讓外部訪問，若只想本機測試可省略或用 '127.0.0.1'
    app.run(host='0.0.0.0', port=8080, debug=True)
```

## 驗證計畫
1.  **啟動服務**: 在終端機執行 `venv\Scripts\python main.py`。
2.  **測試連線**: 開啟瀏覽器訪問 `http://localhost:8080/about-me`。
3.  **確認結果**: 確認頁面顯示「證偉會影分身」。
