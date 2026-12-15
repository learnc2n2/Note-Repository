# HDLBits｜ECE241 2014 Q5a、Q5b

# 題目說明

設計一個串列式二補數轉換器（Serial 2’s Complementer），可處理任意長度的二進位數。

- `x` 每個時脈週期輸入 1 個位元，從最低有效位元（LSB）開始。
- `z` 以相同順序逐位輸出該數的二補數。
- `areset` 為高電位有效的非同步重設訊號。解除重設時開始轉換，再次重設時停止轉換。

### Q5a｜Moore Machine

使用 Moore 型有限狀態機實作轉換器。`z` 由目前狀態決定，在時脈正緣取樣 `x` 並更新狀態後，輸出對應的位元。

### Q5b｜Mealy Machine

依照原題的 Mealy 狀態圖實作相同的轉換功能。`z` 由目前狀態與當下的 `x` 共同決定。題目指定使用 **one-hot 編碼**，兩個狀態分別以 `01` 與 `10` 表示。

原題　[Exams/ece241 2014 q5a](https://hdlbits.01xz.net/wiki/Exams/ece241_2014_q5a) · [Exams/ece241 2014 q5b](https://hdlbits.01xz.net/wiki/Exams/ece241_2014_q5b)

# 解題原理

### Q5a｜Moore Machine

| 目前狀態 CS | 編碼 | NS（x = 0） | NS（x = 1） | 輸出 z |
| --- | --- | --- | --- | --- |
| `CIN1_O0`（初始） | `00` | `CIN1_O0` | `CIN0_O1` | 0 |
| `CIN0_O1` | `11` | `CIN0_O1` | `CIN0_O0` | 1 |
| `CIN0_O0` | `01` | `CIN0_O1` | `CIN0_O0` | 0 |
| `CIN1_O1`（不可達） | `10` | `CIN1_O1` | `CIN1_O1` | 1 |

### Q5b｜Mealy Machine

| 目前狀態 CS | One-hot 編碼 | NS（x = 0） | z（x = 0） | NS（x = 1） | z（x = 1） |
| --- | --- | --- | --- | --- | --- |
| `CIN1`（初始） | `01` | `CIN1` | 0 | `CIN0` | 1 |
| `CIN0` | `10` | `CIN0` | 1 | `CIN0` | 0 |

# 程式實作

### Q5a｜Moore Machine

```verilog
module top_module (
    input clk,
    input areset,
    input x,
    output z
); 
    parameter CIN1_O0 = 0;
    parameter CIN0_O0 = 1;
    parameter CIN1_O1 = 2;
    parameter CIN0_O1 = 3;
    
    reg [1:0] CS, NS;
    
    always @(*) begin
        NS = CS;
        case (CS)
            CIN1_O0: NS = x ? CIN0_O1:CIN1_O0;
            CIN0_O1: NS = x ? CIN0_O0:CIN0_O1;
            CIN0_O0: NS = x ? CIN0_O0:CIN0_O1;
        endcase
    end
    
    always @(posedge clk or posedge areset) begin
        if (areset) CS <= CIN1_O0;
        else CS <= NS;
    end
    
    assign z = (CS == CIN0_O1);
endmodule
```

### Q5b｜Mealy Machine

原稿用 1 個位元表示兩個狀態。若在 Verilog 的 `always` 區塊內對 `z` 賦值，輸出須宣告為 `output reg z`。

```verilog
module top_module (
    input clk,
    input areset,
    input x,
    output z
); 
    parameter CIN1 = 0;
    parameter CIN0 = 1;
    
    reg CS, NS;
    
    always @(*) begin
        NS = CS;
        case (CS)
            CIN1: NS = x ? CIN0:CIN1;
            CIN0: NS = x ? CIN0:CIN0;
        endcase
    end
    
    always @(posedge clk or posedge areset) begin
        if (areset) CS <= CIN1;
        else CS <= NS;
    end
    always @(*) begin
        z = 1'b0;
        case (CS)
            CIN1: z = x ? 1'b1:1'b0;
            CIN0: z = x ? 1'b0:1'b1;
        endcase
    end
endmodule
```

### Q5b｜Mealy Machine（one-hot 版）

此版本以 2 個位元編碼狀態，並使用 `assign` 驅動 `output z`。

```verilog
module top_module (
    input clk,
    input areset,
    input x,
    output z
);
    localparam CIN1 = 2'b01;
    localparam CIN0 = 2'b10;

    reg [1:0] CS, NS;

    always @(*) begin
        case (CS)
            CIN1:    NS = x ? CIN0 : CIN1;
            CIN0:    NS = CIN0;
            default: NS = CIN1;
        endcase
    end

    always @(posedge clk or posedge areset) begin
        if (areset) CS <= CIN1;
        else CS <= NS;
    end

    assign z = (CS == CIN1) ? x : ~x;
endmodule
```
