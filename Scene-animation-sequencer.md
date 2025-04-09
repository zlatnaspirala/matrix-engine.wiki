From [2.3.63]

HTML needed see `app-build.html`: 

```html
	<div id="matrixTimeLine" class="timeLine" style="display:none;">
		<div class="timeLineSlider">
			<p>Matrix Engine Scene Timeline - Size of sequence: <span id="globalAnimSize"></span> </p>
			<p>Frame id: <span id="globalAnimCounter"></span></p>
			<p>Sequence: <span id="globalAnimCurSequence"></span></p>
			<p>Period: <span id="globalAnimPeriod"></span></p>
		</div>
		<div>
			<input type="range" min="1" max="5000" value="0" class="slider" id="timeline">
		</div>
	</div>
```

Initial code : 

```js
  // TEST ANIMATIONLINE
  matrixEngine.matrixWorld.world.useAnimationLine({sequenceSize: 200, totalSequence: 10});


	matrixEngine.matrixWorld.world.addCommandAtSeqIndex(
		function() {
			console.log("WHAT EVER HERE 5")
		} , 5
	)

	matrixEngine.matrixWorld.world.addCommandAtSeqIndex(
		function () {
			console.log("WHAT EVER HERE 10 ")
		} , 10
	)

	matrixEngine.matrixWorld.world.addSubCommand(
		function () {
			console.log("do it for only 100 frame on 3 seq FRAMEID!")
		} , 100 , 3
	) 
```


