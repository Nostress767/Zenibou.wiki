## Check if the window is focused
Use the **W.is_focused** boolean  

## Getting Mouse Input
Use the **Mouse** struct  
Check if the mouse is inside the window with **Mouse.is_focused**  
Mouse coordinates are stored in **Mouse.x** and **Mouse.y**  
Mouse buttons can be accessed with Mouse.**_button_**_**_state_**, where:  
- **_button_** is one of three:
  - left
  - middle
  - right  

- **_state_** is one of three:
  - is_pressed
  - is_held
  - is_released

## Getting Keyboard Input
If the window is focused, keyboard input will be received.  
You can access it through the **Key[]** struct array.  
Ascii keys can be used directly (like Key['a']).  
Non-Ascii keys are enumerated and always begin with a 'k' (like Key[kLeft] for left arrow key) they are:  
``` c
enum OtherKeys {
  kEscape = 128,
  kEnter, kTab,
  kBackspace, kInsert, kDelete,
  kRight, kLeft, kDown, kUp,
  kPageUp, kPageDown, kHome, kEnd,
  kCapslock, kScrollLock, kNumLock,
  kPrintScreen, kPauseBreak,
  kF1, kF2, kF3, kF4, kF5, kF6,
  kF7, kF8, kF9, kF10, kF11, kF12,
  kNumpad0,
  kNumpad1, kNumpad2, kNumpad3,
  kNumpad4, kNumpad5, kNumpad6,
  kNumpad7, kNumpad8, kNumpad9,
  kDecimal,
  kDivide, kMultiply,
  kSubtract, kAdd,
  kLeftShift, kLeftCtrl,
  kLeftAlt, kLeftSuper,
  kRightShift, kRightCtrl,
  kRightAlt, kRightSuper
};
```  
Every key has three accessible states:  
- is_pressed
- is_held
- is_released  

Which are members of the key struct.  

## Getting Joystick Input
Zenibou supports up to 4 joysticks.  
They are accessed through the **_Joystick[]_** struct array, from 0 to 3.  
The **_button[]_** array member holds the state of the following buttons:  
``` c
enum JoystickButtons {
  kDpadUp, kDpadDown, kDpadLeft, kDpadRight,
  kStart, kBack,
  kLeftThumb, kRightThumb, kLeftShoulder, kRightShoulder,
  kA, kB, kX, kY,
  kDualShockLeftTrigger, kDualShockRightTrigger,
  kDualShockHome
};
```
The **_axis[]_** array member holds the value of the following axes:  
``` c
enum JoystickAxes {
  kLeftThumbX, kLeftThumbY, kLeftTrigger,
  kRightThumbX, kRightThumbY, kRightTrigger
};
```

