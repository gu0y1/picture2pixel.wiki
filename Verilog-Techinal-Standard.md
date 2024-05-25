# Top module: picture2pixel
- Contains two parameters: `clk`***(one bit input for clock signal)*** and `JB`***(eight bit output for oled parameter)***
## Module body
```verilog
parameter basys3_clk_freq = 100_000_000;
parameter frame_rate = 12;
    
wire [31:0] clk_param;
    
wire frame_begin, sending_pixels, sample_pixel;
    
wire [12:0] pixel_index_JB;
wire [15:0] oled_data_JB;
    
wire clk_25M, clk_6p25M, clk_frameRate;
    
reg reset = 0;
```
