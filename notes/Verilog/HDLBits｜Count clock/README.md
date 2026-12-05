# HDLBits｜Count clock

## 題目說明

[Count clock - HDLBits](https://hdlbits.01xz.net/wiki/Count_clock)

設計一組計數器，以實現具有 AM/PM 指示功能的 12 小時制時鐘。

計數器使用高速運作的 <code>clk</code> 作為時脈訊號，並透過 <code>ena</code> 的脈衝控制時間遞增（每秒一次）。

- <code>reset</code>：將時鐘重置為 12:00:00 AM。
- <code>ena</code>：控制時鐘是否遞增。
- <code>pm</code>：0 表示 AM，1 表示 PM。
- <code>hh</code>、<code>mm</code>、<code>ss</code>：分別表示小時、分鐘及秒鐘，各由兩位 BCD（Binary-Coded Decimal）數字組成。
  | 訊號 | 位元數 | 數值範圍 |
  | --- | --- | --- |
  | <code>hh</code> | 8 | 01～12 |
  | <code>mm</code> | 8 | 00～59 |
  | <code>ss</code> | 8 | 00～59 |

<code>reset</code> 採用同步重置（Synchronous Reset），且優先權高於 <code>ena</code>，即使 <code>ena = 0</code> 仍可進行重置。

注意 12 小時制的時間轉換規則：

- 11:59:59 AM → 12:00:00 PM
- 11:59:59 PM → 12:00:00 AM
- 12:59:59 PM → 01:00:00 PM

不存在 00:00:00 的時間狀態。

## 解題原理

![](../../../assets/images/Verilog/HDLBits%EF%BD%9CCount%20clock/clock-enable.svg)

- 計數器關係
  - <code>ss</code>、<code>mm</code> 都是 0 \~ 59 的計數器，建立一個 BCD 碼的 <code>counter60</code> 計數器
  - <code>hh</code> 是 1 \~ 12 的計數器，建立一個 BCD 碼的 <code>counter12</code> 計數器
- 進位關係
  <ul>
  <li>
  <code>carry_ss</code> 進位影響 <code>mm + 1</code> 
  </li>
  <li>
  <code>carry_mm</code> 進位影響 <code>hh + 1</code> 
  </li>
  <li>
  <code>carry_hh</code> 進位影響 <code>pm</code> 切換
  </li>
  <li>
  <code>11:59:59</code> 進位時，時、分、秒重置，且 <code>pm</code> 切換
  </li>
  </ul>

## 程式實作

```verilog
module top_module (
    input clk,
    input reset,
    input ena,
    output reg pm,
    output [7:0] hh,
    output [7:0] mm,
    output [7:0] ss
);

    wire carry_ss, carry_mm;

    counter60 cont_ss(clk, reset, ena, ss, carry_ss);
    counter60 cont_mm(clk, reset, carry_ss, mm, carry_mm);
    counter12 cont_hh(clk, reset, carry_mm, hh);

    always @(posedge clk) begin
        if (reset)
            pm <= 1'b0;
        else if ((hh == 8'h11) & carry_mm)
            pm <= ~pm;
    end

endmodule
```

```verilog
module counter60 (
    input clk,
    input reset,
    input ena,
    output reg [7:0] Q,
    output carry
);

    always @(posedge clk) begin
        if (reset) begin
            Q <= 8'd0;
        end else if (ena) begin
            if (Q[0+:4] != 4'd9) begin
                Q[0+:4] <= Q[0+:4] + 4'd1;
            end else if (Q[4+:4] != 4'd5) begin
                Q[0+:4] <= 4'd0;
                Q[4+:4] <= Q[4+:4] + 1'd1;
            end else begin
                Q[0+:4] <= 4'd0;
                Q[4+:4] <= 4'd0;
            end
        end
    end

    assign carry = ena & (Q == 8'h59);

endmodule
```

```verilog
module counter12 (
    input clk,
    input reset,
    input ena,
    output reg [7:0] Q
);

    always @(posedge clk) begin
        if (reset) begin
            Q <= {4'd1, 4'd2};
        end else if (ena) begin
            if (Q == 8'h12) begin
                Q <= {4'd0, 4'd1};
            end else if (Q[0+:4] != 4'd9) begin
                Q[0+:4] <= Q[0+:4] + 4'd1;
            end else begin
                Q[0+:4] <= 4'd0;
                Q[4+:4] <= 4'd1;
            end
        end
    end

endmodule
```
