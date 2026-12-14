# HDLBits｜Edge detect 2

# 題目說明

[Edgedetect2 - HDLBits](https://hdlbits.01xz.net/wiki/Edgedetect2)

對於一個 8-bit 輸入向量，偵測每個位元在相鄰兩個 Clock Cycle 之間是否發生變化（任意邊緣偵測）。

當輸入位元發生 0 → 1 或 1 → 0 的轉換時，對應的輸出位元應在下一個 Clock Cycle 設為 1；若未發生變化，則輸出 0。

以下為時序範例。為了清楚呈現，將 <code>in[1]</code> 與 <code>anyedge[1]</code> 分別顯示。

# 解題原理

- 在每個 <code>clk</code> 正緣，要偵測<code>in</code> 是否有正負邊緣變化
  - 使用 <code>edge_buf</code> 暫存 <code>in</code> 的前態
- 每次比較 <code>edge_buf</code> 、 <code>in</code> 變化
  <table>
  <colgroup>
  <col width="132.41250610351562" />
  <col width="86.05000305175781" />
  <col width="75" />
  </colgroup>
  <tr>
  <td>
  edge\_buf（前態）
  </td>
  <td>
  in（現態）
  </td>
  <td>
  狀態
  </td>
  </tr>
  <tr>
  <td>
  0
  </td>
  <td>
  0
  </td>
  <td>
  穩態
  </td>
  </tr>
  <tr>
  <td>
  0
  </td>
  <td>
  1
  </td>
  <td>
  <b>正緣觸發</b>
  </td>
  </tr>
  <tr>
  <td>
  1
  </td>
  <td>
  0
  </td>
  <td>
  <b>負緣觸發</b>
  </td>
  </tr>
  <tr>
  <td>
  1
  </td>
  <td>
  1
  </td>
  <td>
  穩態
  </td>
  </tr>
  </table>

# 程式實作

```verilog
module top_module (
    input clk,
    input [7:0] in,
    output reg [7:0] anyedge
);
    reg [7:0] edge_buf;

    always @(posedge clk) begin
        edge_buf <= in;
        anyedge <= (in & ~edge_buf) | (~in & edge_buf);
    end
endmodule
```
