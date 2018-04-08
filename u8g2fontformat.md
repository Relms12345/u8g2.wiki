# U8g2 Font Format

<p>
The data format of U8G2 fonts is based on the BDF font format. Its glyphs are compressed
with run-lenght-encoding algorithm.
</p>



<table border>

<tr>
    <th colspan =3>Font Header (23 Bytes)</th>
</tr>
<tr>
    <th >Offset (Byte)</th><th >Size</th><th >Content</th>
</tr>

<tr>
    <td>0. </td><td> 1 Byte </td><td> Number of glyphs  </td>

</tr>
<tr><td>        1. </td><td> 1 Byte </td><td> Bounding Box Mode (not relevant for decoding) </td></tr>
<tr></tr>
<tr><td>        2. </td><td> 1 Byte </td><td> <i>m<sub>0</sub></i> Bit width of Zero-Bit run-length encoding in bitmap</td></tr>
<tr><td>        3. </td><td> 1 Byte </td><td> <i>m<sub>1</sub></i> Bit width of One-Bit run-length encoding in bitmap</td></tr>
<tr><td>        4. </td><td> 1 Byte </td><td> Bit width of glyph bitmap width</td></tr>
<tr><td>        5. </td><td> 1 Byte </td><td> Bit width of glyph bitmap height</td></tr>
<tr><td>        6. </td><td> 1 Byte </td><td> Bit width of glyph bitmap <i>x</i> offset</td></tr>
<tr><td>        7. </td><td> 1 Byte </td><td> Bit width of glyph bitmap <i>y</i> offset</td></tr>
<tr><td>        8. </td><td> 1 Byte </td><td> Bit width of glyph character pitch</td></tr>
<tr></tr>
<tr><td>        9. </td><td> 1 Byte </td><td> Font Bounding Box width</td></tr>      
<tr><td>       10. </td><td> 1 Byte </td><td> Font Bounding Box height</td></tr>    
<tr><td>       11. </td><td> 1 Byte </td><td> Font Bounding Box <i>x</i> Offset</td></tr>      
<tr><td>       12. </td><td> 1 Byte </td><td> Font Bounding Box <i>y</i> Offset</td></tr>      
<tr></tr>
<tr><td>       13. </td><td> 1 Byte </td><td> Ascent (size above baseline) of letter "A"
<tr><td>       14. </td><td> 1 Byte </td><td> Descent (size below baseline) of letter "g"</td></tr>
<tr><td>       15. </td><td> 1 Byte </td><td> Ascent of "("</td></tr>
<tr><td>       16. </td><td> 1 Byte </td><td> Descent of "("</td></tr>
<tr></tr>
<tr><td>    17+18. </td><td> 2 Bytes </td><td> Array offset of glyph "A"</td></tr>  
<tr><td>    19+20. </td><td> 2 Bytes </td><td> Array offset of glyph "a"</td></tr>  
<tr><td>    21+22. </td><td> 2 Bytes </td><td> Array offset of glyph 0x0100</td></tr>
<tr></tr>
    


<tr>
    <td colspan =3></td>
</tr>    
<tr>
    <th colspan =3>Glyph (variable length)</th>
</tr>    
<tr>
    <th >Offset</th><th >Size (uncompressed)</th><th >Content</th>
</tr>
<tr></tr>
<tr><td>        0. </td><td> 1/2 Byte(s) </td><td> Unicode of character/glyph</td></tr>
<tr><td>      	1. (+1)</td><td> 1 Byte </td><td> jump offset to next glyph</td></tr>
<tr></tr>
<tr><td>                </td><td> 1 Byte </td><td> glyph bitmap width (RLE)</td></tr>
<tr><td>                </td><td> 1 Byte </td><td> glyph bitmap height (RLE)</td></tr>
<tr><td>                </td><td> 1 Byte </td><td> glyph bitmap <i>x</i> offset (RLE)</td></tr>
<tr><td>                </td><td> 1 Byte </td><td> glyph bitmap <i>y</i> offset (RLE)</td></tr>
<tr><td>                </td><td> 1 Byte </td><td> character pitch (RLE)</td></tr>
<tr></tr>
<tr><td>                </td><td> <i>n</i> Bytes </td><td> Bitmap (horizontal, RLE)</td></tr>  
<tr></tr>
</table>


<h3>Font header</h3>
<p>
The font header (see table below) is always 23 Bytes long. It contains decoding
parameters for the glyph bitmap data, font outline data, such as overall font bounding box 
dimensions, and index offsets for frequently used character ranges.
</p>

<h3><a name="Glyph_data">Glyph data</a></h3>
<p>
Data for each glyph contains the unicode with 1 or 2 Byte lenght for the range below and above 0x100, respectively.
After that follows the jump offset to the next glyph.
</p>
<p>
For finding the corresponding glyph to a unicode, the array is jumped through, until the correct
unicode is either found or excessed. For the most important code range from 32...255 (decimal), array offsets of important glyphs ('A', 'a' and 0x100) are provided by the font header to minimize search overhead.
</p>
<p>
All following glyph data does not rely on byte boundaries, but their bit widths are provided by the font header (See "Bit width of XX"). Since only relevant bit width for each property is stored instead of full bytes, we have reasonable reduction of stored data without much decoding overhead.
</p>

<h4>Glyph bitmaps</h4>

![u8g2_order](https://user-images.githubusercontent.com/38105124/38458579-1c664c76-3aa0-11e8-8c83-e31e7aee5142.png)




<p>
Glyph bitmaps are 1-Bit horizontally packed bitmaps with tight fit bounding box (see image above). They are
compressed by an ad-hoc run length algorithm. The bit array has
</p>
<ul>
<li><i>m<sub>0</sub></i> Bits (see font header) denoting the number of zeros</li>
<li><i>m<sub>1</sub></i> Bits (see font header) denoting the number of ones</li>
<li><i>n</i> Bits == 1 (to be counted) denoting the number of repetitions of the sequence and</li>
<li><i>1</i> Bit == 0 as stop marker for each sequence.</li>
</ul>
<p>
Run lengths go beyond lines. Glyph bitmaps don't contain end markers, since their widths and heights are known.
</p>


<h3>Bounding boxes</h3>

![u8g2_font_boundingbox](https://user-images.githubusercontent.com/38105124/38458706-776214a6-3aa1-11e8-8625-380d0e5ac612.png)

<p>
In contrast to some other gfx systems, the co-ordinates of the bounding boxes point to the right and upwards.
For the most characters, <i>x</i>-offset is the horizontal distance between the most left pixel of the glyph and the left border, so in the picture above, the <i>x</i>-offset is quite exaggerated. <i>y</i>-offset is the vertical distance between baseline and the lowest pixel. For most glyphs withount descender, it is equal to zero, for glyphs with descender, it is negative.
</p>
<p>
Generally, the font bounding box is the outline of all glyph bounding boxes, with all offsets taken into account.
Due to some large glyphs (e.g. for '@' and '|'), the font bounding box can be quite large - larger that typical character pitch or line height. 
</p>
<p>
There are some fonts, where the font bounding box is a bit larger than the outline of all contained glyphs. This happens, when glyphs are removed. However, this makes no difference in font decoding or display.
</p>

<p>
Fonts can be generated in different bounding box modes:
</p>
<ul>
<li><tt>[t=1]</tt>: Transparent mode. All glyph bounding boxes are tight fit. This generates minimal flash memory footprint.
</li>
<li><tt>[h=2]</tt>: Height mode. All glyph bounding boxes are horizontally tight fit, but have the same height. This allows overwriting text lines without clearing.
</li>
<li><tt>[m=3]</tt>: Monospaced mode. All glyph bounding boxes have the same size, which is equal to font bounding box size.
</li>
</ul>
<p>
Bounding box mode is the second last character of the font name (see <a href="https://github.com/olikraus/u8g2/wiki/fntlistall#u8g2-font-names">font names</a>).
</p>

<h3>Pitches and distances</h3>

<h4>Line pitch</h4>
<p>
For tabular data, the height of the font bounding box is a valid choice for the line pitch. For plain text, Ascents and descent of 'A', 'g' and '(', which are provided by the font header, can serve as base for typographically correct line pitch.
</p>

<h3>Pitches and distances</h3>

<h4>Line pitch</h4>
<p>
For tabular data, the height of the font bounding box is a valid choice for the line pitch. For plain text, Ascents and descent of 'A', 'g' and '(', which are provided by the font header, can serve as base for typographically correct line pitch.
</p>

<h4>Horizontal pitch and line break</h4>
<p>
Horizontal pitch after each glyph is provided by the glyph header data.
</p>
<p>
No preparations for kerning have been taken. Advanced kerning could be implemented manually by counting white space between glyphs in display memory and for calculating of kerning correction. However, one should avoid kerning on LCD screens for better readability.
</p>
<p>
For calculation of line breaks, the width and x-offset of the glyph bounding box are suitable.

<h3>Font Decoder</h3>

<p>
Glyph data (glyph header data as well as glyph bitmap) is stored in bit arrays independent of
byte boundaries to minimize flash memory footprint (see section <a href="#Glyph_data">Glyph data</a>). Each data can be accesses independently and stateless, since all offsets are provided by the font header. However, the decoder functions are designed to decode all glyph data in fixed sequence to increase efficiency.
</p>
<p>
A state variable of type <tt>u8g2_font_decode_t</tt> contains decoder state es well as decoded glyph header data.
The functions <tt>u8g2_font_decode_get_unsigned_bits</tt> and <tt>u8g2_font_decode_get_signed_bits</tt> fetch the byte-independent data, store it to standard fixed-width integer types and update the decoder state variable.
</p>


