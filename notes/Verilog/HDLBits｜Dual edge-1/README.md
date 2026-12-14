# HDLBits｜Dual edge-1

# 題目說明

[Dualedge - HDLBits](https://hdlbits.01xz.net/wiki/Dualedge)

一般的 Flip-Flop 在 Clock 的上升緣（Positive Edge）或下降緣（Negative Edge）觸發，而雙邊緣觸發正反器（Dual-Edge Triggered Flip-Flop）會在 Clock 的兩種邊緣皆觸發。

然而，FPGA 不具備原生的雙邊緣觸發正反器，且 <code>always @(posedge clk or negedge clk)</code> 無法作為合法的 FPGA 正反器合成寫法。

請設計一個在功能上等效於雙邊緣觸發正反器的電路。

注意：兩者的電路行為不一定完全相同。Flip-Flop 的輸出不會因組合邏輯路徑延遲而產生 Glitch，但使用組合邏輯模擬雙邊緣觸發的電路可能產生 Glitch，本題忽略此問題。

# 解題原理

解法２：[HDLBits｜Dual edge-2](../HDLBits%EF%BD%9CDual%20edge-2/README.md)。

- 雙邊緣的取樣 = 正緣觸發取樣 + 負緣觸發取樣
- 使用 <code>clk</code> 控制 MUX，輸出最近取樣的結果
  | 取樣邊緣 | <code>clk</code> 狀態 | 最近更新的 DFF |
  | --- | --- | --- |
  | 正緣 | 正準位 | <code>pos ← d</code> |
  | 負緣 | 負準位 | <code>neg ← d</code> |

# 程式實作

```verilog
module top_module (
    input clk,
    input d,
    output q
);
    reg pos, neg;

    always @(posedge clk) begin
        pos <= d;
    end

    always @(negedge clk) begin
        neg <= d;
    end

    assign q = clk ? pos : neg;
endmodule
```
