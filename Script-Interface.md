# The Scripting Interface

The scripting interface exposes multiple functions, both from macroquad and custom ones.
It also exposes a list of constants (KeyCode, Color, Vec2, Rect, ...), for easy use.

## Constants
### Colors
- LIGHTGRAY
- GRAY
- DARKGRAY
- YELLOW
- GOLD
- ORANGE
- PINK
- RED
- MAROON
- GREEN
- LIME
- DARKGREEN
- SKYBLUE
- BLUE
- DARKBLUE
- PURPLE
- VIOLET
- DARKPURPLE
- BEIGE
- BROWN
- DARKBROWN
- WHITE
- BLACK
- BLANK
- MAGENTA
- WIN98_BG

### KeyCodes
- KEY_SPACE 
- KEY_APOSTROPHE 
- KEY_COMMA 
- KEY_MINUS 
- KEY_PERIOD 
- KEY_SLASH 
- KEY_KEY0 
- KEY_KEY1 
- KEY_KEY2 
- KEY_KEY3 
- KEY_KEY4 
- KEY_KEY5 
- KEY_KEY6 
- KEY_KEY7 
- KEY_KEY8 
- KEY_KEY9 
- KEY_SEMICOLON 
- KEY_EQUAL 
- KEY_A 
- KEY_B 
- KEY_C 
- KEY_D 
- KEY_E 
- KEY_F 
- KEY_G 
- KEY_H 
- KEY_I 
- KEY_J 
- KEY_K 
- KEY_L 
- KEY_M 
- KEY_N 
- KEY_O 
- KEY_P 
- KEY_Q 
- KEY_R 
- KEY_S 
- KEY_T 
- KEY_U 
- KEY_V 
- KEY_W 
- KEY_X 
- KEY_Y 
- KEY_Z 
- KEY_LEFTBRACKET 
- KEY_BACKSLASH 
- KEY_RIGHTBRACKET 
- KEY_GRAVEACCENT 
- KEY_WORLD1 
- KEY_WORLD2 
- KEY_ESCAPE 
- KEY_ENTER 
- KEY_TAB 
- KEY_BACKSPACE 
- KEY_INSERT 
- KEY_DELETE 
- KEY_RIGHT 
- KEY_LEFT 
- KEY_DOWN 
- KEY_UP 
- KEY_PAGEUP 
- KEY_PAGEDOWN 
- KEY_HOME 
- KEY_END 
- KEY_CAPSLOCK 
- KEY_SCROLLLOCK 
- KEY_NUMLOCK 
- KEY_PRINTSCREEN 
- KEY_PAUSE 
- KEY_F1 
- KEY_F2 
- KEY_F3 
- KEY_F4 
- KEY_F5 
- KEY_F6 
- KEY_F7 
- KEY_F8 
- KEY_F9 
- KEY_F10 
- KEY_F11 
- KEY_F12 
- KEY_F13 
- KEY_F14 
- KEY_F15 
- KEY_F16 
- KEY_F17 
- KEY_F18 
- KEY_F19 
- KEY_F20 
- KEY_F21 
- KEY_F22 
- KEY_F23 
- KEY_F24 
- KEY_F25 
- KEY_KP0 
- KEY_KP1 
- KEY_KP2 
- KEY_KP3 
- KEY_KP4 
- KEY_KP5 
- KEY_KP6 
- KEY_KP7 
- KEY_KP8 
- KEY_KP9 
- KEY_KPDECIMAL 
- KEY_KPDIVIDE 
- KEY_KPMULTIPLY 
- KEY_KPSUBTRACT 
- KEY_KPADD 
- KEY_KPENTER 
- KEY_KPEQUAL 
- KEY_LEFTSHIFT 
- KEY_LEFTCONTROL 
- KEY_LEFTALT 
- KEY_LEFTSUPER 
- KEY_RIGHTSHIFT 
- KEY_RIGHTCONTROL 
- KEY_RIGHTALT 
- KEY_RIGHTSUPER 
- KEY_MENU 
- KEY_UNKOWN
---
## Functions
```rust
clear(color: Color)
text(text: str, x: f32, y: f32, size: f32, tint: Color)
circle(x: f32, y: f32, r: f32, color: Color)
line(x1: f32, y1: f32, x2: f32, y: f32, thickness: f32, color: Color)
triangle(v1: Vec2, v2: Vec2, v3: Vec3, color: Color)
rectangle(x: f32, y: f32, w: f32, h: f32, color: Color)
rectangle_lines(x: f32, y: f32, w: f32, h: f32, thickness: f32, color: Color)
msgbox(title: str, content: str)
overlaps(self: Rect, other: Rect) -> bool
texture(texture: &Texture, x: f32, y: f32, tint: Color)
texture(name: str, x: f32, y: f32, tint: Color) -> Result<()>
texture_ex(texture: &Texture, x: f32, y: f32, tint: Color, dest_size: Vec2, rotation: f32)
texture_pro(texture: &Texture, x: f32, y: f32, tint: Color, dest_size: Vec2, source: Rect, rotation: f32, pivot: Vec2)
load_texture(path: str) -> Result<&Texture>
get_texture(name: str) -> Result<&Texture>
deltatime() -> f32
screen_width() -> f32
screen_height() -> f32
last_keypress() -> Option<Key>
key_down(key: Key) -> bool
key_pressed(key: Key) -> bool
key_released(key: Key) -> bool
mouse_down(mb: MouseButton) -> bool
mouse_pressed(mb: MouseButton) -> bool
mouse_released(mb: MouseButton) -> bool
fps() -> i32
vec2(x: f32, y: f32) -> Vec2
vec3(x: f32, y: f32, z: f32) -> Vec3
rect(x: f32, y: f32, w: f32, h: f32) -> Rect
color(r: f32, g: f32, b: f32, a: f32) -> Color
```