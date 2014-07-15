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

### Project Positioning and Activity - n-body
* Projects are positioned in the world in an n-body model, where mass and radius are determined by the project data. 
* n-body choreography gives us objects orbiting in a set pattern. some of these can become unstable and more interesting chaotic orbits occur. fluctuating mass or radius of an object would disrupt the pattern.
* -- how can we disrupt without the object falling out of the world?
* -- what elements of the data provide the mass and radius of the objects
* Can some of these n-body anims be used as internal project animations (open source JS code avail for both the below (and stack more out there):

1. [http://rectangleworld.com/blog/archives/1018](http://rectangleworld.com/blog/archives/1018)
1. [http://mbostock.github.io/protovis/ex/nbody.html](http://mbostock.github.io/protovis/ex/nbody.html)
1. [http://www.princeton.edu/~rvdb/WebGL/nBody.html](http://www.princeton.edu/~rvdb/WebGL/nBody.html)


### Project Positioning and Activity - network graph
* Each project is tagged
* Tag/relationship counts create a web-like structure of the projects
* As a test I used this [table](https://docs.google.com/a/theodi.org/spreadsheets/d/1pCePAG_VaTgwdSHhzFRXN5HBDtoLXZfTISOUOp4QtP4/edit#gid=0) to create a network in Fusion Tables, simply subjectively assigning projects other projects that are similar in some way. 
* We can create relationships between projects by calculating something like the classifications/users and looking at nearest neighbours within a range. Obvs need testing to see if this would fluctuate enough. I think if weighted correctly it would.
* As relationships change the proximity and connections change and the projects will attract or repel each other.
* Q: Would we need to add a continual 'bounce' by oscillation between the last few relationships
* Q: What timeframe should the relationship table be updated
* Q: how would be motion be determined 
* See [http://getspringy.com/](http://getspringy.com/) & [http://arborjs.org/](http://arborjs.org/)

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


