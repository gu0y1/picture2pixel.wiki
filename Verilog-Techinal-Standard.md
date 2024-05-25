# Top module: picture2pixel
- Contains two parameters: `clk`***(one bit input for clock signal)*** and `JB`***(eight bit output for oled parameter).***
## Module body
```verilog
module picture2pixel(input clk, output [7:0] JB);
    parameter basys3_clk_freq = 100_000_000;
    parameter frame_rate = 12;
    
    wire [31:0] clk_param;
    
    wire frame_begin, sending_pixels, sample_pixel;
    
    wire [12:0] pixel_index_JB;
    wire [15:0] oled_data_JB;
    
    wire clk_25M, clk_6p25M, clk_frameRate;
    
    reg reset = 0;
    
    assign clk_param = (basys3_clk_freq / (frame_rate)) - 1;
    
    flexible_clock_signal clk25M (clk, 1, clk_25M);
    flexible_clock_signal clk6p25M (clk, 7, clk_6p25M);
    flexible_clock_signal clkframeRate (clk, clk_param, clk_frameRate);
    
    Oled_Display oledDisplay_JB (clk_6p25M, reset, frame_begin, sending_pixels, sample_pixel,
                                 pixel_index_JB, oled_data_JB, 
                                 JB[0], JB[1], JB[3], JB[4],JB[5], JB[6], JB[7]);
    
    frame_data framedata (clk_frameRate, pixel_index_JB, oled_data_JB);
endmodule
```
## Detailed Implementation
> **flexible_clock_signal**  
> Refer to the [flexible_clock_signal](#flexible_clock_signal-module) module for detailed implementation.  

> **Oled_Display**  
> Refer to the [website](https://github.com/jhol/otl-icoboard-pmodoledrgb-demo/blob/master/fw/src/pmodoledrgb_controller.v#L30) for detailed implementation.

> **frame_data**  
> Refer to the [frame_data](frame_data) for detailed implementation.

> **module variable declaration**  
> ```verilog
> parameter basys3_clk_freq = 100_000_000;
> parameter frame_rate = 12;
>    
> wire [31:0] clk_param;
>   
> wire frame_begin, sending_pixels, sample_pixel;
> 
> wire [12:0] pixel_index_JB;
> wire [15:0] oled_data_JB;
>   
> wire clk_25M, clk_6p25M, clk_frameRate;
>   
> reg reset = 0;
> 
> ```
> - **Wires:**
>   - `clk_param`: Calculated parameter for the frame rate clock divider.
>   - `frame_begin`, `sending_pixels`, `sample_pixel`: Control signals for the OLED display.
>   - `pixel_index_JB`: Index of the current pixel being processed.
>   - `oled_data_JB`: Data for the current pixel.
>   - `clk_25M`, `clk_6p25M`, `clk_frameRate`: Derived clock signals at different frequencies.
> - **Registers:**
> - `reset`: Reset signal for the OLED display.

> **Clock Parameter Calculation**
> ```
> assign clk_param = (basys3_clk_freq / (frame_rate)) - 1;
> ```


# flexible_clock_signal module
