# HDLBits｜Fsm serial dp

# 題目說明

串列接收器每個時脈週期從 `in` 接收 1 個位元，`reset` 為同步重設訊號。

### Fsm serial｜辨識訊框

線路閒置時 `in = 1`。偵測到起始位元 `0` 後，依序接收 8 個資料位元，再檢查停止位元。

- **停止位元為** **`1`**　`done` 拉高一個時脈週期。
- **停止位元為** **`0`**　丟棄該筆資料，`done` 維持為 `0`。等到 `in = 1` 後，才重新尋找起始位元 `0`。

### Fsm serialdata｜並列輸出資料

資料由最低有效位元開始傳送（LSB First），依序對應 `out_byte[0]` 至 `out_byte[7]`。

- `done = 1` 時，`out_byte[7:0]` 須在同一週期輸出剛收到的 8 個資料位元。
- `done = 0` 時，`out_byte` 的值不限（Don't-care）。

### Fsm serialdp｜奇同位檢查

在第 8 個資料位元與停止位元之間加入 1 個同位位元 `P`。

- **檢查範圍**　`D0` 至 `D7` 與 `P` 共 9 個位元，其中 `1` 的總數須為奇數。
- **接收成功**　停止位元為 `1` 且通過奇同位檢查時，`done` 拉高一個週期，`out_byte` 只輸出 8 個資料位元。
- **接收失敗**　`done` 維持為 `0`。若只有同位檢查失敗，可直接尋找下一個起始位元。若停止位元為 `0`，依第一題的規則等待 `in = 1`。

**題目提供的 parity 模組**

每筆資料開始前清除 `odd`，只將資料位元與同位位元送入模組。收完 9 個位元後，`odd = 1` 表示通過檢查。

```verilog
module parity (
    input clk,
    input reset,
    input in,
    output reg odd);

    always @(posedge clk)
        if (reset) odd <= 0;
        else if (in) odd <= ~odd;

endmodule
```

原題連結　[Fsm serial](https://hdlbits.01xz.net/wiki/Fsm_serial) · [Fsm serialdata](https://hdlbits.01xz.net/wiki/Fsm_serialdata) · [Fsm serialdp](https://hdlbits.01xz.net/wiki/Fsm_serialdp)

# 解題原理

### 狀態種類

- `START`：偵測 起始位元，`in == 1'b0`
- `READ`：讀取 8 位元資料位元
- `PARITY`：讀取 1 位元同位位元
- `STOP`：偵測 結束位元，`in == 1'b1`
- `DONE`：準備下一次接收
- `ERR`：`STOP` 沒偵測到結束位元，等待 結束位元，`in == 1'b1`

# 程式實作

```verilog
module top_module(
    input clk,
    input in,
    input reset,    // Synchronous reset
    output [7:0] out_byte,
    output done
); //

    parameter START = 0;
    parameter READ = 1;
    parameter PARITY = 2;
    parameter STOP = 3;
    parameter DONE = 4;
    parameter ERR = 5;
    
    reg [2:0] CS, NS;
    reg [2:0] cont8;
    reg [7:0] out_buf;
    // reg is_odd;
    wire is_odd;
    // Modify FSM and datapath from Fsm_serialdata
    always @(*) begin
        case (CS)
            START: NS = (~in) ? READ:START;
            READ: NS = (cont8 == 3'd7) ? PARITY:READ;
            PARITY: NS = STOP;
            STOP: NS = (in) ? DONE:ERR;
            DONE: NS = (~in) ? READ:START;
            ERR: NS = (in) ? START:ERR;
            default: NS = START;
        endcase
    end
    // New: Add parity checking.
    always @(posedge clk) begin
        if (reset) CS <= START;
        else CS <= NS;
    end
    
    always @(posedge clk) begin
        if (reset) cont8 <= 3'd0;
        else if (CS == READ) cont8 <= cont8 + 3'd1;
        else cont8 <= 3'd0;
    end
    
    always @(posedge clk) begin
        if (reset) out_buf <= 8'd0;
        else if (CS == READ) out_buf <= {in, out_buf[7:1]};
    end
    
    /*
    always @(posedge clk) begin
        if (reset) is_odd <= 1'b0;
        else if (CS == READ || CS == PARITY) is_odd <= is_odd ^ in;
        else if (CS == DONE || CS == ERR) is_odd <= 1'b0;
    end
    */
    parity inst1 (clk,
                  (reset || CS == DONE || CS == ERR),
                  (CS == READ || CS == PARITY) ? in:1'b0,
                  is_odd);
    
    assign out_byte = out_buf;
    assign done = (CS == DONE) & is_odd;
endmodule
```
