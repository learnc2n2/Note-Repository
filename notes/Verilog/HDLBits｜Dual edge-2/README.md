# HDLBits｜Dual edge-2

# 解題原理

解法１：[HDLBits｜Dual edge-1](../HDLBits%EF%BD%9CDual%20edge-1/README.md) 。

### XOR 特性

<ul>
<li>
<code>b ^ b = 0</code>
</li>
<li>
<code>a ^ b ^ b = a</code> 
</li>
</ul>

### 解題應用

<ul>
<li>
定義 <code>p = d ^ n</code> 
</li>
<li>
定義 <code>n = d ^ p</code> 
</li>
<li>
定義 <code>q = p ^ n</code>

- 當 <code>clk</code>剛經過正緣觸發
  - 看作 <code>q = p(更新) ^ n = d ^ n ^ n = d</code>
- 當 <code>clk</code>剛經過負緣觸發
  - 看作 <code>q = p ^ n(更新) = p ^ d ^ p = d</code>
</li>
</ul>

# 程式實作

```verilog
module top_module (
    input clk,
    input d,
    output q
);
    reg p, n;

    always @(posedge clk) begin
        p <= d ^ n;
    end

    always @(negedge clk) begin
        n <= d ^ p;
    end

    assign q = p ^ n;
endmodule
```
