# LFSR｜Linear Feedback Shift Register

# 介紹

- LFSR（線性回授移位暫存器，<b>Linear Feedback Shift Register</b>）
  - 利用 <b>Shift Register 與 XOR 回授邏輯</b>組成
  - 產生週期性偽隨機序列（Pseudo-Random Sequence）的循序邏輯電路。

# LFSR 特性

### <b>狀態轉移</b>

- 假設初始值為 <code>0001</code>，回授函數為：
  $$
  Feedback=Q_3\oplus Q_2
  $$

[開啟互動網頁](https://learnc2n2.github.io/Note-Repository/Verilog/LFSR%EF%BD%9CLinear%20Feedback%20Shift%20Register/)

### <b>最大週期（Maximum Period）</b>

- 對於 N-bit XOR 型 LFSR，若選擇適當的 Tap，最大週期為：
  $$
  T_{\max}=2^N-1
  $$
- 達到最大週期的 LFSR 稱為 Maximal-Length LFSR。<br />並非任意選擇 Tap 都能達到最大週期。
  | Register 位元數 | 最大週期 |
  | --- | --- |
  | 4 | 15 |
  | 5 | 31 |
  | 8 | 255 |
  | 16 | 65,535 |
  | 32 | 4,294,967,295 |

### <b>Lock-up State（鎖死狀態）</b>

- XOR 型 LFSR 不可將 Seed 設定為全 0。
  $$
  0000\rightarrow0000\rightarrow0000
  $$
- XNOR 型 LFSR 則存在全 1 鎖死狀態。

---

# Fibonacci LFSR<b>（集中式）</b>

### 電路架構

- 將多個 Tap 集中進行 XOR，再將結果回授至 Shift Register 的輸入端。

![](../../../assets/images/Verilog/LFSR%EF%BD%9CLinear%20Feedback%20Shift%20Register/download.svg)

- <b>Shift Register：</b> 由 4 個 D Flip-Flop 組成，每個 Clock 進行位移。
- <b>Tap：</b> 取出特定暫存器的輸出，作為回授邏輯的輸入。
- <b>Feedback Logic：</b> 對 Tap 進行 XOR 運算，產生下一個輸入位元。
- <b>Seed：</b> 暫存器的初始數值，決定序列的起始位置。

### 程式寫法

```verilog
module Fibonacci_LFSR (
    input clk,
    input reset,
    output reg [3:0] q
);

    wire feedback;

    assign feedback = q[3] ^ q[2];

    always @(posedge clk) begin
        if (reset) q <= 4'b0001;
        else q <= {q[2:0], feedback};
    end

endmodule
```

# <b>Galois LFSR（分散式）</b>

### 電路架構

- 將 XOR Gate 分散至各個暫存器之間，利用移出的位元進行回授。

![](../../../assets/images/Verilog/LFSR%EF%BD%9CLinear%20Feedback%20Shift%20Register/download-2.svg)

### 程式寫法

```verilog
module Galois_LFSR (
    input clk,
    input reset,
    output reg [3:0] q
);

    always @(posedge clk) begin
        if (reset) q <= 4'b0001;
        else begin
            q[3] <= q[0];
            q[2] <= q[3] ^ q[0];
            q[1] <= q[2];
            q[0] <= q[1];
        end
    end

endmodule
```
