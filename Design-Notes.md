### Language
I chose Python3 because 
* Most Computer Science undergrads at UMN learn it, so in the near term, future students of Mike Weimerskirch are likely to be familiar with it and thus can adapt, extend the program further.
* Many departments at UMN use Python, including the Math department (many grad students and professors are contributing to Project Sage)
* It is easy to obtain, and doesn't require compilation, so it's one less hassle for Game Theorists who may not have a computer science background.

### Program Challenges
Naming functions and variables was hard. I haven't had many classes that involved n-dimensional lattices, so describing what I was doing was hard. For example, I regretted naming the class variable 'rectangle,' but I couldn't think of a more concise way to say 'boundary of the region that has already been explored for periodicity'

### Data Structures
For the 'outcomes,' the container that stores which positions are P-positions or N-Positions,  I chose a dictionary, since a multidimensional array (lists of lists) has the following disadvantages: 
* The size of the dimensions wasn't known ahead of time, so there would be the additional complexity of maintaining and resizing the array at every exploration.
* The value of a position inside the rectangle could, in certain rulesets (including standard), depend on positions outside of the area explored for periodicity. If I maintained the outcomes as a multidimensional array, I would have to keep track of both of the boundary of the lattice that has been explore for periodicity, and the boundary of the positions evaluated.
* The algorithm for evaluating a position involves considering other positions, in a way that tends to look at positions that are 'up' and to the 'right' of the current position, so if using a multidimensional array, there could be a fair bit of memory reserved for positions that will never need to be evaluated. 
Hence it was better to simple maintain a dictionary, the position as the key, and 'P' or 'N' as the value.  

Of course, the positions are notated as vectors, so I used Python's tuple for them since Python requires that dictionary keys be immutable, and tuples, unlike lists in Python, are immutable.  

The reader may have noted that the first position of every list reads 'None.' After several weeks of discussions that followed the following template: "The nth dimension, which is in the n-1th position of the tuple," it was decided that it was just easier to stick 'None' which is Python's version of nil or null into the first position. As Carl Sturtevant said in his Algorithms lectures: memory is relatively cheap these days.

### Iteration
A element in this program is the iterator incrementTupleWithCarry. Since the program needs to be able to handle an abitrary number of dimensions, a way to iterate through the lattice was required. Simply using nested for-loops wasn't an option, since the comparisons require varying numbers of dimensions. Thus the use of the increment function. It works similar to Programming I exercises in implementing aritmatic carry operations: increment the dimension, if it is equal to the boundary of the region in that dimensions, set it to zero and increment the next higher dimensions.  
This function, then, takes in a tuple and the dimension to increment (defaulting to the first) and returns an incremented tuple. It also has a side-effect: it sets the class variable with the last incremented dimension. This provides the various comparison functions a termination condition: if you are examining a three dimensional subregion, stop when the fourth dimension is carried into.