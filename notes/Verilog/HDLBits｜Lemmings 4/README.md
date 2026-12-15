# HDLBits｜Lemmings 4

# 題目說明

設計一個 Moore 有限狀態機（FSM），模擬旅鼠走路、轉向、下落、挖掘與摔死。以下四題的規則逐題累加；<code>areset</code> 為高有效非同步重設，重設後旅鼠向左走。

### Lemmings1｜走路與轉向

- 向左走時，左側碰撞（<code>bump_left = 1</code>）就改向右；向右走時，右側碰撞（<code>bump_right = 1</code>）就改向左。
- 兩側同時碰撞也只轉向一次。用 <code>walk_left</code>、<code>walk_right</code> 表示行走方向。

### Lemmings2｜下落與落地

- 走路時地面消失（<code>ground = 0</code>），開始下落，<code>aaah = 1</code>。
- 落地（<code>ground = 1</code>）後，朝下落前的方向繼續走。
- 開始下落、下落途中、落地當拍的碰撞都不會改變方向。

### Lemmings3｜挖掘

- 只有在地面上走路時，<code>dig = 1</code> 才會開始挖掘，<code>digging = 1</code>。
- 開始後，即使 <code>dig</code> 變回 <code>0</code> 也會繼續挖；直到 <code>ground = 0</code>，轉為下落。落地後恢復原方向。
- 挖掘時忽略碰撞；下落或沒有地面時忽略挖掘指令。
- 走路時若同拍觸發多個條件，優先順序是 <b>下落 ＞ 挖掘 ＞ 轉向</b>。

### Lemmings4｜摔死判定

- <b>只在落地時判定</b>：下落最多 20 拍仍可存活；下落 21 拍以上才會摔死。
- 在空中不論過了幾拍，都維持下落，<code>aaah = 1</code>。
- 摔死後，<code>walk_left</code>、<code>walk_right</code>、<code>aaah</code>、<code>digging</code> 全部為 <code>0</code>，直到重設。

原題：[Lemmings1](https://hdlbits.01xz.net/wiki/Lemmings1) · [Lemmings2](https://hdlbits.01xz.net/wiki/Lemmings2) · [Lemmings3](https://hdlbits.01xz.net/wiki/Lemmings3) · [Lemmings4](https://hdlbits.01xz.net/wiki/Lemmings4)

# 解題原理

### 區分狀態種類

- 所有行為
  - <code>walk_left</code>：行走行為，遇到障礙物，<code>walk_right</code>
  - <code>walk_right</code>：行走行為，遇到障礙物，<code>walk_left</code>
  - <code>aaah</code>：墜落行為，<code>ground == 0</code> 觸發
  - <code>digging</code>：挖掘行為，<code>dig == 1</code> 觸發
  - <code>die</code>：死亡行為，<b>落地 </b>且 <b>達成條件 </b>觸發
- A 類狀態：<code>walk_left</code> 、<code>walk_right</code> 是互相獨立的狀態
- B 類狀態：<code>aaah</code> 、<code>digging</code> 、<code>die</code> 是互相獨立的狀態
- A、B 兩類也互相獨立

### 設計狀態機

#### CS1 狀態轉移表

| State | Condition | Next State | Output |
| --- | --- | --- | --- |
| LEFT | `bump_left = 0` | LEFT | `walk_left = 1` |
| LEFT | `bump_left = 1` | RIGHT | `walk_left = 1` |
| RIGHT | `bump_right = 0` | RIGHT | `walk_right = 1` |
| RIGHT | `bump_right = 1` | LEFT | `walk_right = 1` |

#### CS2 狀態轉移表

| State | Condition | Next State | Output |
| --- | --- | --- | --- |
| NONE | `ground = 1 && dig = 0` | NONE | Don't care |
| NONE | `ground = 0` | AAAH | Don't care |
| NONE | `ground = 1 && dig = 1` | DIGG | Don't care |
| AAAH | `ground = 0` | AAAH | `aaah = 1` |
| AAAH | <code>ground = 1 && FALL < 21</code> | NONE | `aaah = 1` |
| AAAH | <code>ground = 1 && FALL >= 21</code> | DIE | `aaah = 1` |
| DIGG | `ground = 1 && dig = 1` | DIGG | `digging = 1` |
| DIGG | `ground = 1 && dig = 0` | DIGG | `digging = 1` |
| DIGG | `ground = 0` | AAAH | `digging = 1` |
| DIE | Don't care | DIE | All zero |

# 程式實作

```verilog
module top_module(
    input clk,
    input areset,    // Freshly brainwashed Lemmings walk left.
    input bump_left,
    input bump_right,
    input ground,
    input dig,
    output walk_left,
    output walk_right,
    output aaah,
    output digging ); 

    parameter LEFT = 0;
    parameter RIGHT = 1;
    
    parameter NONE = 0;
    parameter AAAH = 1;
    parameter DIGG = 2;
    parameter DIE = 3;

    reg CS1, NS1;
    reg [1:0] CS2, NS2;
    reg [4:0] FALL;
    
    always @(*) begin
        NS1 = CS1;
        case (CS1)
            LEFT: NS1 = bump_left ? RIGHT:LEFT;
            RIGHT: NS1 = bump_right ? LEFT:RIGHT;
        endcase
    end
    
    always @(*) begin
        NS2 = CS2;
        case (CS2)
            NONE: begin
                if (~ground) NS2 = AAAH;
                else if (dig) NS2 = DIGG;
            end
            AAAH: begin
                if (ground) begin
                    NS2 = (FALL >= 21) ? DIE:NONE; 
                end else begin
                    NS2 = AAAH;
                end
            end
            DIGG: NS2 = ground ? DIGG:AAAH;
        endcase
    end
    
    always @(posedge clk or posedge areset) begin
        if (areset) begin
           	CS1 <= LEFT;
            CS2 <= NONE;
        end else if (CS2 != DIE) begin
            if (CS2 == NONE && NS2 == NONE) CS1 <= NS1;
            CS2 <= NS2;
        end
    end
    
    always @(posedge clk or posedge areset) begin
        if (areset) FALL <= 0;
        else if (NS2 == AAAH && FALL < 21) FALL <= FALL + 5'd1;
        else if (NS2 == NONE) FALL <= 0;
    end
    
    assign walk_left = (CS1 == LEFT) && (CS2 == NONE) && (CS2 != DIE);
    assign walk_right = (CS1 == RIGHT) && (CS2 == NONE) && (CS2 != DIE);
    assign aaah = (CS2 == AAAH) && (CS2 != DIE);
    assign digging = (CS2 == DIGG) && (CS2 != DIE);
endmodule
```
