Welcome to the SmartPi wiki!
$$
\begin{align}
\nabla
\end{align}
$$
The full-scale voltage
<math>
<msub>
 <mi>V</mi>
 <mn>FS</mn>
</msub>
</math>
can be computed, that is, the rms of the
sinusoidal voltage that determines a full-scale sinusoid at the
voltage channel ADC inputs.
<math>
<mpadded>
<msub>
 <mi>V</mi>
 <mn>FS</mn>
</msub>
<mo>=</mo>
<mfrac bevelled="false">
 <mi>
  0.5<mo>&times;</mo>
  (<msub>
 <mi>R</mi>
 <mn>3</mn>
 </msub>
 + 
 <msub>
 <mi>R</mi>
 <mn>4</mn>
 </msub>)

 </mi>
 <mi>
 <msub>
 <mi>R</mi>
 <mn>3</mn>
 </msub>
 <msqrt>
      <mrow>
        <mn>2</mn>
      </mrow>
    </msqrt>
 </mi>
 </mfrac>
<mo>=</mo>
396.3334 V[rms]
</mpadded>
</math>
where
<math>
<msub>
 <mi>R</mi>
 <mn>3</mn>
 </msub>
= 4 <mo>&times;</mo>
280<mo>K&Omega;</mo>
</math>
and
<math>
<msub>
 <mi>R</mi>
 <mn>4</mn>
 </msub>
= 1 <mo>K&Omega;</mo>
</math>
are the resistor divider components, and <math>0.5V</math> is
the maximum allowed voltage at ADC inputs.

Initialize the <math>VLEVEL</math> register by
<math>
<mpadded>
<mo>VLEVEL</mo>
<mo>=</mo>
<mfrac>
<mi><msub>
 <mi>V</mi>
 <mn>FS</mn>
</msub></mi>
<mi><msub>
 <mi>V</mi>
 <mn>N</mn>
</msub></mi>
</mfrac>
<mo>&times;</mo>
491520
<mo>=</mo>
846981.6
</mpadded>
</math>
where <math><mi><msub>
 <mi>V</mi>
 <mn>N</mn>
</msub></mi>
<mo>=</mo>
230 V[rms]</math> is the nominal phase voltage of the meter.

Note: <math>VLEVEL</math> is converted from float into integer by cutting the decimal points:
<math>
 <mpadded>
 <mi><msub>
 <mi>VLEVEL</mi>
 <mn>Code</mn>
</msub></mi> 
<mo>=</mo>
 846981
<mo>≙</mo>
0xCEC85
 </mpadded>
</math>.

The ratio of the momentum to the velocity is
the relativistic mass, m.

![f1]

And the relativistic mass and the relativistic
kinetic energy are related by the formula:

![f2]

Einstein wanted to omit the unnatural second term
on the right-hand side, whose only purpose is
to make the energy at rest zero, and to declare
that the particle has a total energy, which obeys:
![f3] which is a sum of the rest energy ![f4]
and the kinetic energy.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{m_0}{\sqrt{1-{\frac{v^2}{c^2}}}}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=E_k=mc^2-m_0c^2
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=E=mc^2
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=m_0c^2
