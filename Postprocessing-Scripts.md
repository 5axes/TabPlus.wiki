Postprocessing scripts included with this plugin : 

[MultiBrim.py](https://github.com/5axes/TabPlus/blob/main/resources/scripts/MultiBrim.py)
----

Script cura to duplicate the initial Brim/skirt to obtain a thick Brim. 


**Note :** Updated for Cura 5.0 & 5.1


![MultiBrim.py](https://github.com/5axes/TabPlus/blob/main/images/multibrim.jpg)
	
	- Brim addition : Number of brim to add to the existing one.
	
	- Brim speed : Speed for the subsequent brims.
	
Multi layer brim height request on Cura Github [#6929](https://github.com/Ultimaker/Cura/issues/6929)
	
Different tests made with the current release (V1.6)

![MultiBrim test](https://github.com/5axes/TabPlus/blob/main/images/multilayerbrim.svg)

[FastFirstInfill.py](https://github.com/5axes/TabPlus/blob/main/resources/scripts/FastFirstInfill.py)
----

Script cura to set a higher filling speed for the first layer.

![FastFirstInfill.py](https://github.com/5axes/TabPlus/blob/main/images/fastfirstinfill.jpg)

	
Original first layer speed before modification
	
	
![First layer speed](https://github.com/5axes/TabPlus/blob/main/images/origine.png)

First layer speed after modification with the script.
	
	
![First layer speed after modification](https://github.com/5axes/TabPlus/blob/main/images/result.png)

[ReduceZBrim.py](https://github.com/5axes/TabPlus/blob/main/resources/scripts/ReduceZBrim.py)
----

Reduce the Z height of the brim ( And also reduce the Flow using the [M221 Command](https://marlinfw.org/docs/gcode/M221.html) )


![ReduceZBrim.py](https://github.com/5axes/TabPlus/blob/main/images/ReduceZBrim.jpg)

	
