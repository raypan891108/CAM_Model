# CAM_Model：色貌模型計算範例

用 Python 計算三種**色貌模型（Color Appearance Model, CAM）**的預測值，觀察同一個顏色在不同模型下的感知屬性（亮度、彩度、色相等）。

範例顏色是一組 Kaleido 彩色電子紙量測到的紅色（CIELAB `L*=26.9, a*=10.9, b*=3`），參考白點使用 D65。

## 包含的模型

| 函式 | 模型 | 輸出 |
|---|---|---|
| `Nayatani95_Model()` | Nayatani 95 | Brightness、Chroma、Colorfulness、Hue Angle、Saturation |
| `ATD95_Model()` | ATD 95 | Brightness、Hue、Saturation |
| `CIECAM02_Model()` | CIECAM02 | Lightness、Brightness、Chroma、Colorfulness、Hue Angle、Saturation |

每個函式都會先把 Lab 轉成 XYZ（`colour` 套件），再交給 `colormath` 的模型類別計算，並把參數（照度、背景亮度等）寫在註解裡。

## 安裝與執行

```bash
pip install -r requirements.txt
python -c "import CAM_Models as m; m.Nayatani95_Model(); m.ATD95_Model(); m.CIECAM02_Model()"
```

檔案本身沒有 `main`，需要用上面的方式呼叫想看的模型函式。

要換成自己的顏色，修改各函式裡的 `LAB_color` 即可。
