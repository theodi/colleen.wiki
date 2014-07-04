DRAFT in progress

- Data > Information > Knowledge - Colleen is not about this, it's about exploring the raw, exploring the feeling/essence… the depth in data
- the key is to elucidate that there is constant human effort happening to analyse the data sets for science
- less visualising data, more visualising human effort


Definition of variables which require mapping to data.

Each project community/group has a **theme** which determines its look and feel, and a **mode** which defines its behaviour. 

Each project has a theme and a mode for **individuals** within it (polygons) and for the **community** as a whole.

### Questions for animation
* How are the polygons placed (location)?
* How do we keep the animation sparse?
* Should projects appear at the same time or individually? If individually, how is the active project chosen?
* What happens when there is no user activity?
* When a project moves to the foreground, how does the transition work?
does it scale up from its background position to the centre, and the previous foreground one scale down back to its original position? or perhaps it fades out and back in again larger? 
* Does everyone see roughly the same thing, i.e. does the server-side know which project is foregrounded, and updates the client accordingly?
* Is there a difference in the animation rules depending on whether the project is in the foreground?
* How are the projects positioned in the background, and should this be determined server-side? 


### Rules
* Only 2D shapes and motion
* Shapes should be geometric but as if [hand drawn](http://www.pinterest.com/pin/515662226056773834/) 
* Motion should be smooth but slow, subtle, elegant

### Project Variables
* title
* project status (active / inactive / trail)
* [popularity](Popularity) (rank of project with most users over set timeframe)
* number of polygons
* [patina](patina)
* lighting
* animation
* [colour palette](colour-palette)
* polygon interaction

Individual polygons:
* ID
* status (active / inactive / ghost)
* number of sides
* [colour palette](colour-palette)
* style (alpha/texture)
* motion
* .  1. node 
* .  2. face
* .  3. vector
* .  4. speed
* shadow/trail/extension
* inner shape
* outer shape
* interaction between individuals
* sound(s)
* origin


