This project uses a custom save format called LB1. This allows us to remove any awkward rotations and stuff that could interrupt searches (eg. rotated trash cells). Currently we only support storing the dimensions and cells of a level (no placeables, title, etc).

## Syntax
`LB1 <width:10> <height:10> <cells:17>`

Cells:
------
|Code|Cell|Code|Cell|Code|Cell|Code|Cell|
|--|--|--|--|--|--|--|--|
|1|![Generator Right](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/01.png)|2|![Generator Down](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/02.png)|3|![Generator Left](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/03.png)|4|![Generator Up](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/04.png)|
|5|![Mover Right](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/05.png)|6|![Mover Down](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/06.png)|7|![Mover Left](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/07.png)|8|![Mover Up](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/08.png)|
|9|![CW Rotator](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/09.png)|a|![CCW Rotator](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/10.png)|b|![Push Cell](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/11.png)|c|![Slide Horizontal](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/12.png)|
|d|![Slide Vertical](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/13.png)|e|![Enemy](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/14.png)|f|![Trash Cell](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/15.png)|x|![Inmoveable](https://github.com/adhd-ev/CelLibrary-of-Babel/blob/main/TEXTURES/16.png)|
|0|Empty|

## Special Operators:
* `C*X`: Repeat the cell `C` `X` times. Example: `a1*54` = `a111114`