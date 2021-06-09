## Drift
Two times are selected (t<sub>1</sub> and t<sub>2</sub>).  These times are usually the times of two manual measurements.<br>
The script calculates the slope of the manual measurements (m<sub>M</sub>) and the transducer data at times t<sub>1</sub> and t<sub>2</sub> (m<sub>T</sub>).<br>
The drift is the difference in slope between the manual measurements and the transducer measurements (m<sub>M</sub> - m<sub>T</sub>) between the two times (m*(t<sub>1</sub> - t<sub>2</sub>)).

<a href="https://www.codecogs.com/eqnedit.php?latex=\bg_white&space;m&space;=&space;\frac{(M_{1}-T_{1})-(M_{2}-T_{2})}{t_{1}-t_{2}}&space;=&space;m_{M}&space;-&space;m_{T}&space;=&space;\frac{(M_{1}-M_{2})}{t_{1}-t_{2}}&space;-&space;\frac{(T_{1}-T_{2})}{t_{1}-t_{2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\bg_white&space;m&space;=&space;\frac{(M_{1}-T_{1})-(M_{2}-T_{2})}{t_{1}-t_{2}}&space;=&space;m_{M}&space;-&space;m_{T}&space;=&space;\frac{(M_{1}-M_{2})}{t_{1}-t_{2}}&space;-&space;\frac{(T_{1}-T_{2})}{t_{1}-t_{2}}" title="m = \frac{(M_{1}-T_{1})-(M_{2}-T_{2})}{t_{1}-t_{2}} = m_{M} - m_{T} = \frac{(M_{1}-M_{2})}{t_{1}-t_{2}} - \frac{(T_{1}-T_{2})}{t_{1}-t_{2}}" /></a>

## Offsets 
Offsets are calculated as follows<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\bg_white&space;b_{1}&space;=&space;(M_{1}-T_{1})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\bg_white&space;b_{1}&space;=&space;(M_{1}-T_{1})" title="b_{1} = (M_{1}-T_{1})" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\bg_white&space;b_{2}&space;=&space;(M_{2}-T_{2})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\bg_white&space;b_{2}&space;=&space;(M_{2}-T_{2})" title="b_{2} = (M_{2}-T_{2})" /></a>

## Scripts
All calculations for drift are done in the `Drifting` class.
* `breakpoints_calc` breaks the transducer data into chunks based on the timing of the manual measurements.  Note that sometimes manual measurements are made, but transducer data isn't downloaded. Each chunk is individually drift-corrected.
* `beginning_end` collects all the relevant beginning and end points from the manual (M<sub>1</sub> at time t<sub>1</sub> and M<sub>2</sub> at time t<sub>2</sub>) and transducer data (T<sub>1</sub> at time t<sub>1</sub> and T<sub>2</sub> at time t<sub>2</sub>)
* `slope_intercept` calculates the slopes and intercepts using the above formulas and the beginning and end points from `beginning_end`
