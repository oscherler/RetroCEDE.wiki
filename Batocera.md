## Tips

* It should be possible to assign a key combination to open the MAME menu (not the Retroarch menu) from within the *Input (general)* section of the MAME menu;

* In the MAME Input menu, to change the assignment of a button instead of adding additional combinations, switch the focus to another button and come back;

* If you make some changes in the Retroarch settings through the menus, then go to *Configuration File -> Save New Configuration*, it will create a file called `mame078plus_libretro.cfg` (assuming you’re in the MAME core) in `share/system/.config/retroarch/config` (the `.config` folder is hidden). Search there for the options you changed, e.g. `video_threaded = "false"` and `input_poll_type_behavior = "0"`, prefix them with `mame.retroarch.` (or another system name, like `gb` or `nes`,) and add them to `batocera.conf`.

* For settings you want for all systems, you can add them to `share/system/configs/retroarch/retroarchcustom.cfg`. A few of those are overridden by Batocera at each game launch, but most aren’t. A nice one to set there is `rgui_show_start_screen = "false"`, to get rid of the “Welcome to Retroarch” message every time you open the menu;

* Every per-system setting set like this in `batocera.conf` can also be set per-game. Instead of the `mame.retroarch.`, use `mame["gradius.zip"].retroarch.`, where the name inside the brackets and quotes is the file name of the ROM.

## Reducing Lag in MAME

Tested for Gradius: disable *Threaded Video* and set *Input Polling* to *Early*. In `batocera.conf`, add:

```
# disable threaded video and set input polling to “Early” to reduce lag considerably 
mame.retroarch.video_threaded="false"
mame.retroarch.input_poll_type_behavior="0" # Early
```

## Setting the Shader Per-System

If you want the `crt-pi.glslp` shader to be applied to all MAME games, you can create folder `share/shaders`, create a file called `crt-pi.glslp` in there with this content (it’s a copy of `/usr/share/batocera/shaders/crt/shaders/crt-pi.glsl`, that you have to get through SSH, with the paths made absolute (`/usr/share/batocera/shaders/crt/shaders/crt-pi.glsl`) instead of relative (`shaders/crt-pi.glsl`)):

```
shaders = "1"
shader0 = "/usr/share/batocera/shaders/crt/shaders/crt-pi.glsl"
filter_linear0 = "true"
wrap_mode0 = "clamp_to_border"
mipmap_input0 = "false"
alias0 = ""
float_framebuffer0 = "false"
srgb_framebuffer0 = "false"
```

and in `batocera.conf`, add the following line:

```
mame-renderer.shader=crt-pi
```

To set a shader for a particular game, use:

```
mame["gradius.zip"]-renderer.shader=crt-pi
```

## To Do

* Save autofire config