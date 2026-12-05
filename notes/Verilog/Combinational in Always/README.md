# Combinational in Always

# <b>Latch 產生原因</b>

- Latch 是記憶元件，會保留先前的數值。
- 在 <code>always @(*)</code> 中，若一個訊號在某些執行條件下<b>沒有被賦值，</b>該訊號便需要保留先前的數值
- 例如：
  - 某條執行條件沒有對 <code>y</code> 賦值。
  - 某個分支寫成 <code>y = y</code>。

# <b>if-else 賦值不完整</b>

<columns>
<column ratio="50">
- 產生 Latch

```verilog
always @(*) begin
	if (en)
      out = in;
end
```
</column>
<column ratio="50">
- 不產生 Latch

```verilog
always @(*) begin
  if (en)
      out = in;
  else
      out = 0;
end
```
</column>
</columns>

# <b>case 賦值不完整</b>

<columns>
<column ratio="50">
- 產生 Latch

```verilog
always @(*) begin
  case (sel)
      2'b00: out = a;
      2'b01: out = b;
  endcase
end
```
</column>
<column ratio="50">
- 不產生 Latch

```verilog
always @(*) begin
  case (sel)
      2'b00: out = a;
      2'b01: out = b;
      default: out = 0;
  endcase
end
```
</column>
</columns>

# <b>使用 Default Assignment 避免 Latch</b>

- 在 <code>always @(*)</code> 的開頭設定預設值，確保每條執行路徑都有賦值。

```verilog
always @(*) begin
    out = 0;

    if (en)
        out = in;
end
```
