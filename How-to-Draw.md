## The D function
```c
void D(i32 x, i32 y, u32 color);
```
X and Y are the coordinates for the window screen. Starting from the bottom-left corner at (0,0), the coordinate system is equivalent to the first quadrant, the farthest point being (Window.starting_width - 1, Window.starting_height - 1) at the top-right corner.  
  
The color is a 32 bit unsigned integer in the RGBA format. There is no transparency, so the alpha channel is merely for word alignment.  
  
The engine uses a framebuffer which stretches from [ 0, 0, Window.starting_width, Window.starting_height ] to [ 0, 0, Window.width, Window.starting_height ] keeping the Window.starting_width/Window.starting_height aspect ratio when resizing.  
The D function then updates this framebuffer with the color supplied, which is then drawn at EndFrame().  
Since the window is single buffered, this means that any pixel data drawn to the screen is kept from one frame to the other, requiring drawing over it to change the pixels.  

## The C function
```c
void C(u32 color);
```
This function clears the screen with the given color.  
The implementation of it just calls D on every pixel with the color.