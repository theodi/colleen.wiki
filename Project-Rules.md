The set of projects used by the application are specified in:
client/data/src/projects.json

Test project sets are in the same folder with different suffixes, e.g.:
client/data/src/projects_anim_test.json

Individual projects require an SVG file that specifies the shape geometry and a rule file in JSON format. These files are saved in:
client/data/src/

Shape IDs are pulled from the SVG file. Parents and Children are accepted 1, 1.1, 1.2 etc but not grandchildren. IDs can be grouped into an array to apply an animation to a bunch of objects.

### Project Rule files


Project level:

* name - 		Project id. Matches Zooniverse API values
* x - 		initial x position
* y - 		initial y position
* sx - 		initial x scale
* sy - 		initial y scale
* rotation - 		initial rotation
* animation - 	Project level animations

Shape level:

* id - 		Shape id, matches svg id.
* sx - 		initial x scale
* sy - 		initial y scale
* rotation - 		initial rotation
* opacity - 		initial opacity
* fill - 		initial fill colour
* animation - 	Shape level animations

Animations:
Parameters for all animations using time-series data:

* type - 		Animation type. Determines which parameters required
* dataType - 	Classification data: ‘c’, User data: ‘u’
* data - 		Time-series data to use: min, min15, hour, day (todo: add week and month)
* tween - 	Interpolation function between time series values: id (identity/no tween), linear
* fn - 		Function applied to time-series values: id (identity/no function), sqrt
* duration - 	Min and max number of seconds to run through time-series animation. Currently only min value is used.
* time - 	Initial time in seconds at which to start animation. If duration is 8 seconds and time is 4 seconds, the animation starts half way through time-series data

Animation Types
Generic animation types:

* scale -  	sx, sy: min and max scale values
* rotate - 	rotation: min and max scale values
* opacity - 	range: min and max opacities
* colour - 	fills: Colours, range: min and max in range [0,1]
* translate -	dir: Direction x or y, range: min and max translation. Scale is the same as svg file.
* circle - 	speed: min and max number of degrees per second to rotate, radius: radius of circle, in scale of svg file.

Specific project animations:

* bat - 		parameters for sonar/bouncing animation
* grass - 		scaling top shape nodes 
 
