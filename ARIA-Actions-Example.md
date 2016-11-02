Here is example of simple ARIA Actions, to understand how it works with robot in ROS+Aria enviroment.

# ArActionLimiterForwards  

Constructor & Destructor Documentation:  
`ArActionLimiterForwards::ArActionLimiterForwards`  
       `( 	const char *  	name = "speed limiter",`  
		`double  	stopDistance = 250,`  
		`double  	slowDistance = 1000,`  
		`double  	slowSpeed = 200,`  
		`double  	widthRatio = 1 `
        )'  

`Constructor.`  
`Parameters:`  
    `name	        name of the action`  
    `stopDistance	distance at which to stop (mm)`  
    `slowDistance	distance at which to slow down (mm)`  
    `slowSpeed	        speed allowed at slowDistance, scales to 0 at slow distance (mm/sec)`  
    `widthRatio	        Ratio of the width of the box to look at to the robot radius (multiplier) `  

Example in .cpp file:  
`// limiter for close obstacles`  
`teleop->addAction(new ArActionLimiterForwards("speed limiter near", 300, 600, 250), 95);`   
`// basic values 300,600,250`  
`// limiter for far away obstacles`   
`teleop->addAction(new ArActionLimiterForwards("speed limiter far", 300, 1100, 400), 90);`  
`//basic values 300,1100,400`  
`//Numbers 90 and 95 are for priority of the actions (100 being the highest, 0 the lowest)`


