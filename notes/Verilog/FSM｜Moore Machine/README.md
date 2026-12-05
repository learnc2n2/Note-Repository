# FSM｜Moore Machine

# 特性

- 輸出僅由當前狀態（Current State）決定。
  $$
  \begin{aligned}
  S_{next}&=f(S_{current},X)\\
  Y&=g(S_{current})
  \end{aligned}
  $$
- <b>輸出與 Input 無直接關係</b>
  - Input 改變不會直接造成 Output 改變。
  - 通常需等待下一個有效 Clock Edge 更新狀態。
- <b>通常需要較多狀態</b>
  - 不同的輸出結果可能需要建立不同狀態。

# <b>狀態圖</b>

- Output 標示於 State 內部。

![](../../../assets/images/Verilog/FSM%EF%BD%9CMoore%20Machine/moore-state-diagram-960.svg)

# 程式寫法

![](../../../assets/images/Verilog/FSM%EF%BD%9CMoore%20Machine/moore_abcd_state_table.svg)

```verilog
module Moore (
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

	// Output Logic: Current State
	assign out = (CS == D);

endmodule
```
