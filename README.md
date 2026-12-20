# RayCastDemo
A port of the ray casting chapter (chap 6) of *Tricks of the Game-Programming Gurus* (1994), by André LaMothe et al.: first to modern C++ and SDL2, then onto the 8-bit [Arduboy](https://arduboy.com/).

![The raycaster running on an Arduboy](media/arduboy-raycaster.gif)

The 1994 code was written for DOS. I made it compile, then refactored it one revision at a time, logging each step below, until the renderer was small and clear enough to run on a 128×64 pixel monochrome handheld with 2.5 KB of RAM and no FPU.

| Folder | What it is |
| --- | --- |
| [`RayCastDemo/`](RayCastDemo/) | The SDL2 port for Windows and Visual Studio, with a 2D minimap and a lookup-table generator. |
| [`arduboy/`](arduboy/) | The same renderer on the Arduboy, with the lookup tables stored in flash. |

## Building

**Windows:** open `RayCastDemo.sln` in Visual Studio and run. SDL2 is included in the repository. The project targets the VS 2019 toolset (v142); newer versions of Visual Studio offer to retarget it when you open it. Move with WASD, the arrow keys or the numpad. Click the minimap to teleport.

**Arduboy:** open `arduboy/arduboy.ino` in the Arduino IDE with the [Arduboy2](https://github.com/MLXXXp/Arduboy2) library installed, select *Arduino Leonardo* and upload. Or use the command line:

```
arduino-cli compile --fqbn arduino:avr:leonardo arduboy
```

The sketch uses 26.6 KB of the 28 KB of program flash, mostly for the lookup tables, and 1.2 KB of RAM. Steer with the D-pad.

## The port, revision by revision

### Revision 0: 
- initalize SDL2 (window, renderer and inputs)
- copy-paste the original Ray.cpp
- write a facade to translate between the original dependencies and SDL: 
  - Eg: _moveto, _lineto, _setcolor, _drawrect, getch, clear
  - ignoring: _settextposition and drawing text on screen (let's keep it simple)
- delete dead code (Timer), replace all far*-types and _fmalloc-calls
- replace original level loading- and parsing with an inline constexpr array
- rename original "main" to "run"
- add SDL_RenderPresent() & SDL_Delay() to the main loop
- Fix OG bug: move map drawing into the main loop so it's not lost on updates.

Bugs: 
+ the movement code is buggy (can't move)
+ using _getch means you have to focus the console window to control the app, but otherwise we're in business. 

It compiles, runs and renders. Time to start refactoring!

### Revision 1: 
- Make Ray a class, use the constructor to accept the renderer and input manager. 
- comment out 143 lines of movement code (let's keep it simple)
- replace all #defines' with typed- and scoped constexpr
- (manually) translate original color palette indexes to RGB values
- name all literals
- simplify and cache repeated math expressions where appropriate. Eg:

```cpp
//original code
if (block==0)
    {

    _setcolor(15);
    _rectangle(_GBORDER,column*CELL_X_SIZE/4,row*CELL_Y_SIZE/4,
                column*CELL_X_SIZE/4+CELL_X_SIZE/4-1,row*CELL_Y_SIZE/4+CELL_Y_SIZE/4-1);

    }
else
    {

    _setcolor(2);
    _rectangle(_GFILLINTERIOR,column*CELL_X_SIZE/4,row*CELL_Y_SIZE/4,
                column*CELL_X_SIZE/4+CELL_X_SIZE/4-1,row*CELL_Y_SIZE/4+CELL_Y_SIZE/4-1);

    }
```

```cpp
//refactored code
if (block == 0){
    _setcolor(White);
    _rectangle(RectStyle::OUTLINE, left, top, right, bottom);
}else{
    _setcolor(DarkGreen);
    _rectangle(RectStyle::FILL, left, top, right, bottom);
}
```

### Revision 2: 
- create a translation table for palette index -> rgba value. (allows me to use the original code without manually memorizing which number is what color)
- set up game loop for continual rendering instead of only drawing when there's keyboard input
- clean up the movement code:
  - move it to a function to give it a name: "updateViewPoint"
  - replace magical literals, simplify expressions, etc. as per above.
  - create a private ViewPoint type, make it a member and replace the local x/z/angle with this member. (enables further refactorings, as we can now break the 143 line function into constituent parts)

Bugs:
+ There's a crashing bug with the y-intersection going out of range, causing us to read out-of-bounds on the map and crashing. Temporary clamp the y-intersection value and come back later to debug the math.

### Revision 3: 
- clean the RayCaster
  - replace magical literals, simplify expressions, etc. as per above. 
  - unhoist 31 stack variables - place them near first use, and update their type appropriately. (64bit OS, don't need to use long...)
- separate movement code and collision code in "updateViewPoint" by moving the collision stuff to "checkCollisions"
- separate movement code and view port-clearing code in "updateViewPoint", by moving the render calls to "clearViewPort". 
  - also: give names to all coordinates used for drawing the viewport.
- simplify checkCollision with a "bool isWall(x, y)"-helper function
- add utily "clamp" to get rid of repeated if/else statements

### Revision 4: 
- fix all compiler warnings
- fix all static analysis warnings
- remove my ColorRegister-enum. If I'm changing the original function signatures to accept an enum value, I might as well have them take the SDL_Color directly.
- fix some spelling misstakes
- added support to conveniently check multiple keys for a single action "InputManager::isAnyKeyDown(Keys)"
- added mouse interaction (teleport player by clicking on the map). Mainly done to help me understand the coordinate system.
- begin digging out currently implicit values and give them names: resolution, FOV, ray count, map scale etc

### Interlude: the magic constant `0xFFC0`
![The SDL2 port at revision 4: the minimap with the ray fan, and the 3D view](media/pc-revision-4.png)

LaMothe's optimised version finds the first cell boundary a ray can cross with `y & 0xFFC0` instead of `CELL_HEIGHT * (y / CELL_HEIGHT)`. [My commit message](https://github.com/ulfben/RayCastDemo/commit/c8fbdfe) from that day ends with *"I have no idea why that value works"*. The book's explanation is "x % 64 == x AND 63", but that only holds when N is a power of two, and it never says so.

<details>
<summary>Why it works</summary>

`CELL_HEIGHT * (y / CELL_HEIGHT)` rounds `y` down to a multiple of 64, because integer division throws away the remainder. `0xFFC0` is 65536 − 64: every bit is 1 except the lowest six, which hold the remainder of a division by 64. AND-ing with it clears exactly those bits:

```
0000 0000 1110 0000   y        = 224
1111 1111 1100 0000   0xFFC0
0000 0000 1100 0000   y_bound  = 192
```

Same result, no division or multiplication. Any power of two at least as large as the world (1024 units), minus 64, works. 512 doesn't, because it would also clear the bit for 512. The code now derives `MAGIC_CONSTANT` from the world and cell sizes, and uses `static_assert` to check that both are powers of two.
</details>

### Revision 5: 
- activated hardware rendering and vsync with SDL2
- made 2D map rendering a compile-time setting
- simplified the drawing API (removed _moveto), which enabled me to const all methods
- reduced the size of the lookup tables by ~23% (13,447kB -> 10,405kB @ 320x240px 60° FoV) :
    - inverse cos and sin now share a table (realizing that sin(x) == cos(x+90))
    - the cos lookup table now only cover FoV angles instead of the full 360 degrees 
- removed multiple redundant constants and a bunch of calculations by commiting to some limitations
    - a cell is always square, and a power-of-2
    - the world is always square, and a power-of-2
- replaced a lot of division with shifts
- split ray_caster into separate functions for horizontal and vertical walls, which massively clarifies their logic
- fixed the off-by-1 error with the raycaster drawing on the (bottom and right) viewport boundaries.
- split the code into separate files as a first step in creating a cross-platform facade
    - Config (settings and constants)
    - Graphics (drawing routines), 
    - LevelData (map layout and isWall(x,y))
    - ViewPoint (player position, view angle, movement code, collision checking)
    - MiniMap
   
### Revision 6:
- coordinate system is no longer reversed in-world vs. on screen. (let me stop inverting the axis in all rendering routines)
- cleaned up the mixed code styles (esp. function and method names)
- re-organized the file hierarchy (visual studio added all new files to top-level directory)
- converted LevelData to a bitmap representation (save 220 Byte of RAM, at the price of (potentially) slower look-up)
- ... more t/c. 

### Revision 7: the Arduboy port
- narrowed the drawing API to `drawVerticalLine(x, y, height)`. It's all the ray caster actually needs, and it maps straight onto the Arduboy's `drawFastVLine`.
  - so the Graphics-facade became a 20-line struct per platform: clear, present, set color, draw a vertical line.
- added a printer that writes every lookup table out as C++ source. The Arduboy can't fit the tables in RAM, so they're generated on the PC and pasted into `arduboy/LUT.h`, stored in flash (`PROGMEM`) and read with `pgm_read_float`.
- removed the +1 padding from all lookup tables, which simplified every loop condition (`< ANGLE_360` instead of `<=`).
  - fixed the Arduboy render bug this caused (the table printer cut the output short by one index).
- added error checking to the LevelData and statistics for the lookup tables (looking for ways to shrink the data types and precision).
- added `isFacingLeft`, `isFacingRight`, `isFacingUp` and `isFacingDown` to clarify the ray caster.
- the Arduboy version shares the structure of the PC version (Config, LevelData, RayCaster, ViewPoint, Utils), trimmed down to what the device needs. Input stayed platform-specific: `ViewPoint::update` reads the Arduboy buttons directly.

### TODO:
- convert globals to arguments where possible, to make dependencies explicit
  
### Bugs: 
- KeyMap can no longer be constexpr constructed for some reason?
- Some combinations of viewport width & FOV will result in 1 pixel gaps being rendered when facing up (90), down (270) or right (360).
  - need to figure out what the relationship between these values are.

## Credits and license
The ray casting code comes from chapter 6 of *Tricks of the Game-Programming Gurus* (Sams, 1994), by André LaMothe et al. The port, refactoring and Arduboy version are mine and released under the [MIT license](LICENSE); the original code remains its authors'.

The Arduboy version was first published separately as [ArduboyRayCaster](https://github.com/ulfben/ArduboyRayCaster). Its history is merged into this repository under `arduboy/`.