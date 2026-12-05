# FSM｜Mealy Machine

# 特性

- 輸出由當前狀態（Current State）與輸入（Input）共同決定。
  $$
  \begin{aligned}
  S_{next}&=f(S_{current},X)\\
  Y&=g(S_{current},X)
  \end{aligned}
  $$
- <b>輸出與 Input 有直接關係</b>
  - 不需等待 Clock Edge 即可改變輸出。
- <b>反應速度較快</b>
  - 僅需經過組合邏輯的傳播延遲。
- <b>通常需要較少狀態</b>
  - 同一狀態可以根據不同 Input 產生不同 Output。

# <b>狀態圖</b>

- Output 標示於狀態轉移路徑上。
  ![](../../../assets/images/Verilog/FSM%EF%BD%9CMealy%20Machine/download.svg)

# 程式寫法

![](../../../assets/images/Verilog/FSM%EF%BD%9CMealy%20Machine/mealy_abcd_state_table.svg)

```verilog
module Mealy (
	input clk,
	input reset,
	input in,
	output out
);

	localparam [1:0] A = 2'b00;
	localparam [1:0] B = 2'b01;
	localparam [1:0] C = 2'b10;
	localparam [1:0] D = 2'b11;

	reg [1:0] CS, NS;

	// Next State Logic
	always @(*) begin
		NS = CS;
		case (CS)
			A: NS = in ? B : A;
			B: NS = in ? B : C;
			C: NS = in ? D : A;
			D: NS = in ? B : C;
		endcase
	end

	// State Register
	always @(posedge clk) begin
		if (reset) CS <= A;
		else CS <= NS;
	end

	// Output Logic: Current State + Input
	assign out = (CS == C) && in;

endmodule
```
