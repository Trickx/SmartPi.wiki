The VLEVEL register is used in the algorithm that computes the fundamental active and reactive powers.

The full-scale voltage *V<sub>FS</sub>* can be computed, that is, the rms of the
sinusoidal voltage that determines a full-scale sinusoid at the voltage channel ADC inputs.

![](http://mathurl.com/yd8bapue.png)

where ![](http://mathurl.com/ybtcwos7.png) and ![](http://mathurl.com/y8jxoeth.png) are the resistor divider components, and 0.5V is the maximum allowed voltage at ADC inputs.

Register VLEVEL shall be initialized by

![](http://mathurl.com/y7wpovqu.png)

where ![](http://mathurl.com/ycfe29ed.png) is the nominal phase voltage of the meter.

[Octave Online Workspace](http://octave-online.net/?s=UiGIQxyVGbAxEmdIPAbFHfhUSwMIRlDZiDGObgdZRVWhlxze)