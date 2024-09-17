# The Scripting Interface

The scripting interface exposes multiple functions, both from macroquad and custom ones.
It also exposes a list of constants (KeyCode, Color, Vec2, Rect, ...), for easy use.

## Interface


### Keys
```rust
const KEY_SPACE = ...;
const KEY_APOSTROPHE = ...;
const KEY_COMMA = ...;
const KEY_MINUS = ...;
const KEY_PERIOD = ...;
const KEY_SLASH = ...;
const KEY_KEY0 = ...;
const KEY_KEY1 = ...;
const KEY_KEY2 = ...;
const KEY_KEY3 = ...;
const KEY_KEY4 = ...;
const KEY_KEY5 = ...;
const KEY_KEY6 = ...;
const KEY_KEY7 = ...;
const KEY_KEY8 = ...;
const KEY_KEY9 = ...;
const KEY_SEMICOLON = ...;
const KEY_EQUAL = ...;
const KEY_A = ...;
const KEY_B = ...;
const KEY_C = ...;
const KEY_D = ...;
const KEY_E = ...;
const KEY_F = ...;
const KEY_G = ...;
const KEY_H = ...;
const KEY_I = ...;
const KEY_J = ...;
const KEY_K = ...;
const KEY_L = ...;
const KEY_M = ...;
const KEY_N = ...;
const KEY_O = ...;
const KEY_P = ...;
const KEY_Q = ...;
const KEY_R = ...;
const KEY_S = ...;
const KEY_T = ...;
const KEY_U = ...;
const KEY_V = ...;
const KEY_W = ...;
const KEY_X = ...;
const KEY_Y = ...;
const KEY_Z = ...;
const KEY_LEFTBRACKET = ...;
const KEY_BACKSLASH = ...;
const KEY_RIGHTBRACKET = ...;
const KEY_GRAVEACCENT = ...;
const KEY_WORLD1 = ...;
const KEY_WORLD2 = ...;
const KEY_ESCAPE = ...;
const KEY_ENTER = ...;
const KEY_TAB = ...;
const KEY_BACKSPACE = ...;
const KEY_INSERT = ...;
const KEY_DELETE = ...;
const KEY_RIGHT = ...;
const KEY_LEFT = ...;
const KEY_DOWN = ...;
const KEY_UP = ...;
const KEY_PAGEUP = ...;
const KEY_PAGEDOWN = ...;
const KEY_HOME = ...;
const KEY_END = ...;
const KEY_CAPSLOCK = ...;
const KEY_SCROLLLOCK = ...;
const KEY_NUMLOCK = ...;
const KEY_PRINTSCREEN = ...;
const KEY_PAUSE = ...;
const KEY_F1 = ...;
const KEY_F2 = ...;
const KEY_F3 = ...;
const KEY_F4 = ...;
const KEY_F5 = ...;
const KEY_F6 = ...;
const KEY_F7 = ...;
const KEY_F8 = ...;
const KEY_F9 = ...;
const KEY_F10 = ...;
const KEY_F11 = ...;
const KEY_F12 = ...;
const KEY_F13 = ...;
const KEY_F14 = ...;
const KEY_F15 = ...;
const KEY_F16 = ...;
const KEY_F17 = ...;
const KEY_F18 = ...;
const KEY_F19 = ...;
const KEY_F20 = ...;
const KEY_F21 = ...;
const KEY_F22 = ...;
const KEY_F23 = ...;
const KEY_F24 = ...;
const KEY_F25 = ...;
const KEY_KP0 = ...;
const KEY_KP1 = ...;
const KEY_KP2 = ...;
const KEY_KP3 = ...;
const KEY_KP4 = ...;
const KEY_KP5 = ...;
const KEY_KP6 = ...;
const KEY_KP7 = ...;
const KEY_KP8 = ...;
const KEY_KP9 = ...;
const KEY_KPDECIMAL = ...;
const KEY_KPDIVIDE = ...;
const KEY_KPMULTIPLY = ...;
const KEY_KPSUBTRACT = ...;
const KEY_KPADD = ...;
const KEY_KPENTER = ...;
const KEY_KPEQUAL = ...;
const KEY_LEFTSHIFT = ...;
const KEY_LEFTCONTROL = ...;
const KEY_LEFTALT = ...;
const KEY_LEFTSUPER = ...;
const KEY_RIGHTSHIFT = ...;
const KEY_RIGHTCONTROL = ...;
const KEY_RIGHTALT = ...;
const KEY_RIGHTSUPER = ...;
const KEY_MENU = ...;
const KEY_UNKOWN= ...;
```

### Colors
```rust
const LIGHTGRAY  = ...;
const GRAY       = ...;
const DARKGRAY   = ...;
const YELLOW     = ...;
const GOLD       = ...;
const ORANGE     = ...;
const PINK       = ...;
const RED        = ...;
const MAROON     = ...;
const GREEN      = ...;
const LIME       = ...;
const DARKGREEN  = ...;
const SKYBLUE    = ...;
const BLUE       = ...;
const DARKBLUE   = ...;
const PURPLE     = ...;
const VIOLET     = ...;
const DARKPURPLE = ...;
const BEIGE      = ...;
const BROWN      = ...;
const DARKBROWN  = ...;
const WHITE      = ...;
const BLACK      = ...;
const BLANK      = ...;
const MAGENTA    = ...;
const WIN98_BG   = ...;
```

### Functions
```rust
fn clear(color: Color)
fn text(text: str, x: f32, y: f32, size: f32, tint: Color)
fn circle(x: f32, y: f32, r: f32, color: Color)
fn line(x1: f32, y1: f32, x2: f32, y: f32, thickness: f32, color: Color)
fn triangle(v1: Vec2, v2: Vec2, v3: Vec3, color: Color)
fn rectangle(x: f32, y: f32, w: f32, h: f32, color: Color)
fn rectangle_lines(x: f32, y: f32, w: f32, h: f32, thickness: f32, color: Color)
fn msgbox(title: str, content: str)
fn overlaps(self: Rect, other: Rect) -> bool
fn texture(texture: &Texture, x: f32, y: f32, tint: Color)
fn texture(name: str, x: f32, y: f32, tint: Color) -> Result<()>
fn texture_ex(texture: &Texture, x: f32, y: f32, tint: Color, dest_size: Vec2, rotation: f32)
fn texture_pro(texture: &Texture, x: f32, y: f32, tint: Color, dest_size: Vec2, source: Rect, rotation: f32, pivot: Vec2)
fn load_texture(path: str) -> Result<&Texture>
fn get_texture(name: str) -> Result<&Texture>
fn deltatime() -> f32
fn screen_width() -> f32
fn screen_height() -> f32
fn last_keypress() -> Option<Key>
fn key_down(key: Key) -> bool
fn key_pressed(key: Key) -> bool
fn key_released(key: Key) -> bool
fn mouse_down(mb: Mouse) -> bool
fn mouse_pressed(mb: Mouse) -> bool
fn mouse_released(mb: Mouse) -> bool
fn fps() -> i32
fn vec2(x: f32, y: f32) -> Vec2
fn vec3(x: f32, y: f32, z: f32) -> Vec3
fn rect(x: f32, y: f32, w: f32, h: f32) -> Rect
fn color(r: f32, g: f32, b: f32, a: f32) -> Color
```

### Types
```rust
type Vec2    = struct { x: f32, y: f32 };
type Vec3    = struct { x: f32, y: f32, z: f32 };
type Rect    = struct { x: f32, y: f23, w: f32, h: f32 };
type Color   = struct { r: f32, g: f23, b: f32, a: f32 };
type Key     = enum { ... };   // private
type Texture = struct { ... }; //private
type Mouse   = enum { Left = 0, Middle = 1, Right = 2, Unknown = 255 };
``` 

### Methods
```rust
impl Texture {
	fn width(this) -> f32
	fn height(this) -> f32
}
impl Rect {
	fn size(this) -> Vec2
	fn center(this) -> Vec2
}
```
