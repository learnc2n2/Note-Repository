# HDLBits｜Conway life-1

# 題目說明

[Conwaylife - HDLBits](https://hdlbits.01xz.net/wiki/Conwaylife)

康威生命遊戲（Conway's Game of Life）是一種二維細胞自動機（Cellular Automaton）。

遊戲在二維網格中進行，每個細胞具有兩種狀態：

- <code>1</code>：存活（Alive）
- <code>0</code>：死亡（Dead）

每經過一個時間步（Time Step），各細胞根據周圍存活的鄰居數量更新狀態。

| 存活鄰居數量 | 下一個狀態 |
| --- | --- |
| 0～1 | 死亡 |
| 2 | 維持原狀態 |
| 3 | 存活 |
| 4～8 | 死亡 |

原始遊戲使用無限大的網格，但本題使用 <b>16 × 16 的環形網格（Toroidal Grid）</b>，網格的上下邊界及左右邊界彼此相連。

例如，位於 <code>(0,0)</code> 的細胞具有以下 8 個鄰居：

![](../../../assets/images/Verilog/HDLBits%EF%BD%9CConway%20life-1/download.svg)

16 × 16 的網格以一個 256-bit 向量表示，每 16 個位元代表一列。

| 向量範圍 | Row |
| --- | --- |
| <code>q[15:0]</code> | 0 |
| <code>q[31:16]</code> | 1 |
| <code>q[47:32]</code> | 2 |
| ... | ... |
| <code>q[255:240]</code> | 15 |

HDLBits 支援 SystemVerilog，因此也可以使用二維向量進行設計。

### <b>訊號說明</b>

| 訊號 | 功能 |
| --- | --- |
| <code>clk</code> | 時脈訊號 |
| <code>load</code> | 在下一個 Clock Edge 將 <code>data</code> 載入 <code>q</code>，用於設定初始狀態 |
| <code>data</code> | 256-bit 初始網格狀態 |
| <code>q</code> | 256-bit 當前網格狀態 |

遊戲狀態應在每個 Clock Cycle 推進一個 Time Step。

# 解題原理

解法２：[HDLBits｜Conway life-2](../HDLBits%EF%BD%9CConway%20life-2/README.md) 。

### 基底模組

- 建立一個 <code>Conway_Machine</code> 模組，可以輸入九宮格訊號，得出中心訊號的變化
- <code>Conway_Machine</code> 計算八個鄰居的存活數 <code>sum</code>
  - <code>sum = 3</code> 時下一代存活
  - <code>sum = 2</code> 時保留中心格 <code>in[4]</code> 的狀態
  - 其餘情況死亡

### 座標映射

- 使用 座標 <code>(i,j)</code> 映射 <code>q</code> 的實際位址
  - 座標 <code>(i,j)</code> 對應 <code>q[16*i + j]</code>
- 使用 <code>L</code> 、<code>R</code>、<code>U</code>、<code>D</code>代表周圍位元與中心的位址位移關係
  - 圖中以 <code>(0,0)</code> 為中心，依 <code>Conway_Machine.in</code> 的位元順序排列。
    ![](../../../assets/images/Verilog/HDLBits%EF%BD%9CConway%20life-1/conway-wrap.svg)

# 程式實作

```verilog
module top_module(
    input clk,
    input load,
    input [255:0] data,
    output reg [255:0] q ); 

    wire [255:0] q_next;

    generate
        genvar i, j;
        for (i = 0; i < 16; i = i + 1) begin : game1
            for (j = 0; j < 16; j = j + 1) begin : game2
                localparam int center = 16*i + j;
                localparam int L = (j < 15)? 1 : -15;
                localparam int R = (j > 0)? -1 : 15;
                localparam int U = (i < 15)? 16 : -16*15;
                localparam int B = (i > 0)? -16 : 16*15;
                Conway_Machine inst(
                    .in({q[center + U + L], q[center + U], q[center + U + R],
                         q[center + L],     q[center],     q[center + R], 
                         q[center + B + L], q[center + B], q[center + B + R]}),
                    .out(q_next[center])
                ); 
            end
        end
    endgenerate
    always @(posedge clk) begin
        if (load) q <= data;
        else q <= q_next;
    end
endmodule
```

```verilog
module Conway_Machine (
    input [8:0] in,
    output out
);
    wire [3:0] sum = in[8] + in[7] + in[6] + in[5] + in[3] + in[2] + in[1] + in[0];
    assign out = (sum == 4'd3) |
                 ((sum == 4'd2) & in[4]);
endmodule
```
