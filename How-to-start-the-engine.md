## The StartEngine function
```c
i32 StartEngine(i32 size_x, i32 size_y, const char* name);
```
The first two arguments denote the width and height respectively of the window that will be spawned by the StartEngine function.  
  
The last argument is a string containing the window name.  
It supports all UTF-8 text (at least on Windows).  
## The main loop
To keep the window alive, you need to keep the program running.  
The Window.is_running variable should tell if the window continues for another frame or not, and will be used in the main while loop.  
The BeginFrame() and EndFrame() functions denote the beginning and end of every "frame".  
The engine doesn't keep the vertical synchronization of the display, instead calling the while loop as often as possible (using 100% of the thread).  
Neither busy-waiting or sleeping are planned to be implemented at the moment, any timed event should use the Clock struct members to keep track.  
  
Knowing all of this, the main loop can be implemented as follows:
```c
while(Window.is_running){
    BeginFrame();
    // Do something here
    EndFrame();
}
```
User input is captured in the BeginFrame() function and updated at the EndFrame() function. It can be accessed through the Key[] array, ASCII input can be used as the index directly while any other keys require enumerated values (check the OtherKeys enum).
The window is drawn in the EndFrame().  
If you wish to prematurely continue the loop, make sure to call EndFrame before doing so.  
