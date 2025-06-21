# UTF-8 string renderer

The Graphics Library used in MM allows to render UTF-8 encoded strings in SRB2. Such feature was primarily developed to make the in-mod translation process easier and more readable as well as to replace the old Extended ASCII encoding systems. The feature is quite simple: Put a string (with non-English characters) in an UTF-8 encoded `.lua` file and then call the <code>V_DrawUnicode()</code> function to render the string. Unicode characters from `U+0010` to `U+FFFF` are supported by the renderer. The font for each Unicode character is taken from the `UNIC####` graphics lump (MM automatically scans for the loaded graphics with such name pattern), where `####` is the Unicode character number **in hexadecimal form**. *Please take into consideration that the renderer relies on the 8x8 pixel font for the Unicode characters*.


## Color & translucency codes in a UTF-8 string

Color & Translucency work nearly identically to the vanilla SRB2 but require some workaround. Because both  SRB2 and the Unicode standard use the `U+0080`-`U+00FF` character range, 2 additional text codes were implemented to manipulate the text color & translucency effects.
| ASCII/Unicode Value | Escape code | Description |
| --- | --- | --- |
| 1 | `\1` | **Start of Header**. This code will tell the UTF-8 renderer to interpret the next byte in the string as the SRB2 text color & translucency code instead of the Unicode character. |
| 4 | `\4` | **End of Text**. Clear the text color & translucency effects. A shortcut to the `\1\x80` byte sequence. |

***Example:*** <code>"This is a \1\x85Red\4 colored text with a \1\xB0translucency\4 effect applied"</code>

# Text Patches

As an alternative to the regular Patch files, MM HUD Library provides a way to draw bitmap graphics provided by the **Text**. This is developed primarily for the **Language Files** as these will most likely not be packed in a `.pk3` archive (to additionally include all required graphics).
<br><br>
You must be very familliar how the `TIME` HUD label in vanilla SRB2 looks (if not you can open the game right now and see it)(this label can also be found in `srb2.pk3` as `STTTIME` lump). All you need to know about the Text Patch is that it is a bitmap representation of an image where every charater is a pointer to SRB2 palette's color. This is what `STTTIME` patch looks like as Text Patch:

```lua
local BMP_TIME_INFO = { --offset values
	xoff = 0, --X
	yoff = 0  --Y
}
local BMP_TIME = { --actuall Patch data
	"IIIIII\x1FFFII\x1FFF\xFFII\x1FFF\xFFFF\xFFII\x1FFFIIIIII\x1F",
	"IIIIII\x1FFFII\x1FFF\xFFII\x1FFF\xFFFF\xFFII\x1FFFIIIIII\x1F",
	"\xFFFFII\x1F1F\x1FFFII\x1FFF\xFFIII\xFFFF\xFFIII\x1FFFII\x1F1F\x1F1F\x1F",
	"\xFFFFII\x1FFF\xFFFFII\x1FFF\xFFIIII\xFFIIII\x1FFFII\x1F",
	"\xFFFFII\x1FFF\xFFFFII\x1FFF\xFFIIIIIIIII\x1FFFIIIII\x1F",
	"\xFFII\x1FFF\xFFFFII\x1FFF\xFFII\x1FIII\x1FII\x1FFFIIIII\x1F",
	"\xFFII\x1FFF\xFFFFII\x1FFF\xFFII\x1F1FI\x1FFFII\x1FFFII\x1F1F\x1F1F",
	"\xFFII\x1FFF\xFFFFII\x1FFF\xFFII\x1FFF\x1FFF\xFFII\x1FFFII\x1F",
	"\xFFII\x1FFF\xFFFFII\x1FFF\xFFII\x1FFF\xFFFF\xFFII\x1FFFIIIIII\x1F",
	"\xFFII\x1FFF\xFFFFII\x1FFF\xFFII\x1FFF\xFFFF\xFFII\x1FFFIIIIII\x1F",
	"\xFF1F\x1F1F\xFFFF\xFF1F\x1F1F\xFFFF\x1F1F\x1FFF\xFFFF\xFF1F\x1F1F\xFF1F\x1F1F\x1F1F\x1F1F"
}
```

*If you have eyes like Neo from the Matrix you can already see the image.* But don't worry if you don't because this is actually a simplified/optimized version of the Text Patch where some of the Hexadecimal values are converted into ASCII Characters (the `\x49` value here got converted into `I`) and Hexadecimal values are 16-bit (`\x1F` is 8-bit value, `\x1F1F` is 16-bit but is read as two characters). `\xFF` is a translucent pixel, `\x49` (or `I`) points to color Yellow in SRB2's palette, `\x1F` is color black.
<br><br>
Getting the height of such Patch is as simple as getting the length of the table where it is stored. To get the width you can use <code>**V_TextPatchWidth(*string[]* textpatch)**</code> function
```lua
print(#BMP_TIME) --height, prints 11
print(V_TextPatchWidth(BMP_TIME)) --width, prints 31
```
<br><br>
To make a color swap you will need to use the <code>**V_TextPatch_SwapColor(*string[]* textpatch, *int* color1, *int* color2)**</code> function. Last two arguments are specifying the source and the target colors (`color1` will be swapped with `color2`). The function returns a Text Patch with swapped color.

# List of HUD Library functions

| Name | Return value | Description |
| --- | --- | --- |
| <code>**V_LoadPatch**(*drawer* v, *string* patchName)</code> | nil | Load (precache) the Patch into the memory. The cached patch can be accesed with <code>MM.graphics[patchName]</code>. |
| <code>**V_UnloadPatch**(*string* patchName)</code> | nil | Unload the Patch from the memory. This function simpy changes the value of <code>MM.graphics[patchName]</code> to <code>nil</code>. |
| <code>**V_LoadUnicode**(*drawer* v, *int* character)</code> | nil | Load (precache) the Unicode character graphic into the memory dedicated to storing the precached font graphics (<code>MM.graphics.unicode</code> table). The function searches for the graphics lump called as `UNIC####`, where `####` is the hexadecimal form of the <code>character</code> argument. <code>character</code> can range from `0` to `65535` (`0xFFFF` in hex). This function is called automatically by <code>**V_GetUnicodePatch**()</code> function during the render process for each unloaded, but required to display, character |
| <code>**V_GetUnicodePatch**(*drawer* v, *int* character)</code> | *patch_t* | A function to retrieve a font graphic for the Unicode character from the <code>MM.graphics.unicode</code> table. If the font graphic is not loaded, a <code>V_LoadUnicode()</code> function is called and then the *patch_t* graphic is returned. This is a safe way to get the font graphic rather than directly accessing the <code>MM.graphics.unicode</code> table. |
| <code>**V_DrawStrUnicode**(*drawer* v, *int* x, *int* y, *string* str, [*int* videoflags, [*bool* small?]])</code> | nil | An alternative to <code>**v.drawString()**</code>. <code>str</code> is the string (encoded in UTF-8) to render. If <code>small?</code> is set to `true`, it will draw the string in half of the normal size. **This function calls <code>V_GetUnicodePatch()</code> and <code>V_LoadUnicode()</code> functions during runtime to load the missing font graphics into the memory** |
| <code>**V_DrawStrUnicode_Center**(*drawer* v, *int* x, *int* y, *string* str, [*int* videoflags, [*bool* small?]])</code> | nil | An alternative to <code>**v.drawString()**</code> with the `"center"` alignment flag. Uses <code>**V_DrawStrUnicode()**</code> to render the string relatively centered. The <code>x</code> coordinate is the center. |
| <code>**V_DrawStrUnicode_Right**(*drawer* v, *int* x, *int* y, *string* str, [*int* videoflags, [*bool* small?]])</code> | nil | An alternative to <code>**v.drawString()**</code> with the `"right"` alignment flag. Uses <code>**V_DrawStrUnicode()**</code> to render the string right-aligned. The <code>x</code> coordinate is the right edge of the string. |
| <code>**V_StrWidthUnicode**(*string* str, [*int* videoflags, [*bool* small?]])</code> | *int* | An alternative to the <code>**v.stringWidth**()</code> but for <code>**V_DrawStrUnicode**()</code> drawing function. Get the width of the UTF-8 string in pixels, arguments like <code>videoflags</code> or <code>scale</code> are also accounted in the final size. |
| <code>**V_DrawTextPatch**(*drawer* v, *int* x, *int* y, *int* xoff, *int* yoff, string[]* data, *int* flags)</code> | nil | Draws a patch using the <code>data</code> in a text form at (x, y) coordinates (with the offset set by <code>xoff</code> and <code>yoff</code>). <code>data</code> is a table of strings, each table element represents a row and each symbol in <code>data[row]</code> corresponds to the color value from the SRB2's palette. |
| <code>**V_TextPatchWidth**(*string[]* data)</code> | *int* | Returns the width of the Text Patch in pixels. |
| <code>**V_TextPatch_SwapColor**(*string[]* data, *int* sourceColor, *int* targetColor)</code> | *string[]* | Swaps each <code>sourceColor</code> pixel to <code>targetColor</code> in a Patch. This function returns the Patch with the swapped colors. |
| <code>**V_GetTextPatchOffsetX**(*string* language, *string* patchname)</code> | *int* | Get the Patch's <code>x</code> offset coordinate from <code>MM.text[language][patchname.."_INFO"]</code> field (if exists). |
| <code>**V_GetTextPatchOffsetY**(*string* language, *string* patchname)</code> | *int* | Get the Patch's <code>y</code> offset coordinate from <code>MM.text[language][patchname.."_INFO"]</code> field (if exists). |
| <code>**V_ScrollTextPatch_Vertical**(*string[]* patch, *int* offset, *boolean* side)</code> | *string[]* | Scroll the Text Patch vertically by <code>offset</code> pixels. By default, the patch is scrolled from right to left, but if </code>side</code> is set to `true`, the patch is scrolled from left to right instead. |
