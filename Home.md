h1. jquery.mb.valueSlider


[[ http://dl.dropbox.com/u/1976976/gitHub//mb.valueSlider.jpg ]]

jquery.mb.valueSlider let you set a range between two numbers (positive or negative) and catch a value by dragging a cursor.

h2. go to "demo page":http://pupunzi.com/#mb.components/mb.valueSlider/valueSlider.html
go to "blog page":http://pupunzi.open-lab.com/mb-jquery-components/mb-valueSlider/

h2. Dependencies:
  * *needed*: jquery.metadata.js (http://plugins.jquery.com/project/metadata)

h2. JS call for the menu:
<pre><code>
      $("#ex2 .mb_slider").mbSlider({
        maxVal:255,
        onSlideLoad:function(){changeColor($("#R").mbgetVal(),$("#G").mbgetVal(),$("#B").mbgetVal());},
        onSlide:function(){changeColor($("#R").mbgetVal(),$("#G").mbgetVal(),$("#B").mbgetVal());}
      });
</code></pre>

h2. HTML constructor for the header:

<pre><code>
    <div id="ex2" style="display:inline-block;position:relative;">
      <div id="R" class="mb_slider {rangeColor:'red',negativeColor:'#ffcc00', startAt:100, grid:1, maxVal:255}" style="display:inline-block;"></div><br>
      <div id="G" class="mb_slider {rangeColor:'lime',negativeColor:'#ffcc00', startAt:45, grid:1, maxVal:255}" style="display:inline-block;"></div><br>
      <div id="B" class="mb_slider {rangeColor:'blue',negativeColor:'#ffcc00', startAt:74, grid:1, maxVal:255}" style="display:inline-block;"></div>
    </div>
</code></pre>

h2. Parameters:

<b>maxVal</b>: (int) - set the max value for the slider 
<b>minVal</b>: (int) - set the min value for the slider 
<b>grid</b>: (int) - set the step interval for the slider 
<b>showVal</b>: (boolean) - define if the actual value of the slider is shown
<b>onSlideLoad</b>: function(o){} - a callback fired once the slider is initialized
<b>onStart</b>: function(o){} - a callback fired once the slider start sliding
<b>onSlide</b>: function(o){} - a callback fired once the slider slids
<b>onStop</b>: function(o){} - a callback fired once the slider stop sliding

h2. Metadata parameters:

rangeColor: (string) - the color of the range bar
negativeColor: (string) - the color of the negative range bar
startAt: (int) - the start position of the slider
grid: (int) - the step interval for the slider 
maxVal: (int) - the max value for the slider 
minVal: (int) - the min value for the slider

h2. Methods:

<b>$.fn.mbsetVal(val)</b> - with this you can change the file a player is playing.
<b>$.fn.mbgetVal()</b> - with this you can change the file a player is playing.

Ex.:
<pre><code>
$('#sl1').mbsetVal(100);
$('#sl1').mbgetVal(100);
</code></pre>

