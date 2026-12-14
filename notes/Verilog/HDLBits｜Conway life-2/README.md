# HDLBits｜Conway life-2

# 解題原理

解法１：[HDLBits｜Conway life-1](../HDLBits%EF%BD%9CConway%20life-1/README.md) 。

### 加法運算化簡

- 相鄰的中心位元判斷會使用到重複的區塊
  ![](../../../assets/images/Verilog/HDLBits%EF%BD%9CConway%20life-2/download.svg)
- 建立一個 3 位元加總的模組，可以在不同位置重複利用
  - <code>FA</code> 為三位元的加法器
- 將上、中、下三列的 <code>sum3</code> 相加，得到九宮格總數 <code>sum9[C]</code>
  - 每個 <code>sum3</code> 可供上下相鄰的三個九宮格共用。

### 加總判斷狀態

- 下表以 <code>N</code> 表示八個鄰居的存活數
- 以 <code>d</code>表示中心的存活狀態
- 以 <code>q</code> 表示更新後，中心的存活狀態
  <table header-row="true">
  <colgroup>
  <col />
  <col />
  <col />
  <col width="38.337501525878906" />
  </colgroup>
  <tr>
  <td>
  <code>N</code> 
  </td>
  <td>
  <code>d</code> 
  </td>
  <td>
  對應的 <code>sum9</code> 
  </td>
  <td>
  <code>q</code> 
  </td>
  </tr>
  <tr>
  <td>
  $N<2$
  </td>
  <td>
  $\text{Don't Care}$
  </td>
  <td>
  $\text{sum9}<3$
  </td>
  <td>
  $0$
  </td>
  </tr>
  <tr>
  <td>
  $N=2$
  </td>
  <td>
  $d=0$
  </td>
  <td>
  $\text{sum9}=2$
  </td>
  <td>
  $0$
  </td>
  </tr>
  <tr color="red_bg">
  <td>
  $N=2$
  </td>
  <td>
  $d=1$
  </td>
  <td>
  $\text{sum9}=3$
  </td>
  <td>
  $1$
  </td>
  </tr>
  <tr color="red_bg">
  <td>
  $N=3$
  </td>
  <td>
  $d=0$
  </td>
  <td>
  $\text{sum9}=3$
  </td>
  <td>
  $1$
  </td>
  </tr>
  <tr color="red_bg">
  <td>
  $N=3$
  </td>
  <td>
  $d=1$
  </td>
  <td>
  $\text{sum9}=4$
  </td>
  <td>
  $1$
  </td>
  </tr>
  <tr>
  <td>
  $N=4$
  </td>
  <td>
  $d=0$
  </td>
  <td>
  $\text{sum9}=4$
  </td>
  <td>
  $0$
  </td>
  </tr>
  <tr>
  <td>
  $N>4$
  </td>
  <td>
  $\text{Don't Care}$
  </td>
  <td>
  $\text{sum9}>4$
  </td>
  <td>
  $0$
  </td>
  </tr>
  </table>
- <code>sum9 = 3</code>：更新狀態為 1
- <code>sum9 = 4</code> 且 <code>d = 1</code>：更新狀態為 1
- 其餘更新狀態為 0

# 程式實作

```verilog
module top_module(
    input clk,
    input load,
    input [255:0] data,
    output reg [255:0] q );

    wire [1:0] sum3 [0:255];
    wire [3:0] sum9 [0:255];
    wire [255:0] q_next;
    generate
        genvar i, j;
        for (i = 0; i < 16; i = i + 1) begin : gen_sum1
            for (j = 0; j < 16; j = j + 1) begin : gen_sum2
                localparam int C = 16*i + j;
                localparam int L = (j == 15) ? -15:1;
                localparam int R = (j == 0) ? 15:-1;
                localparam int U = (i == 15) ? -16*15:16;
                localparam int B = (i == 0) ? 16*15:-16;

                FA gen_sum(q[C + L], q[C], q[C + R],
                           sum3[C][0], sum3[C][1]);

                assign sum9[C] = sum3[C + U] + sum3[C] + sum3[C + B];

                assign q_next[C] = (sum9[C] == 3) | ((sum9[C] == 4) & q[C]);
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
module FA (
    input A,
    input B,
    input C,
    output sum,
    output cout
);
    wire net1, net2, net3;
    assign net1 = A ^ B;
    assign net2 = A & B;
    assign net3 = net1 & C;
    assign sum = net1 ^ C;
    assign cout = net2 | net3;
endmodule
```
