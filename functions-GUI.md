**Functions_GUI**
Realize by: ArrayList

**initFromFile(String file)**
Init a new collection of functions from a file
parameter file - the file name
throws IOException if the file does not exists of unreadable (wrong format)

**saveToFile(String file)**
parameter file - the file name
throws IOException if the file is not writable

**drawFunctions(int width, int height, Range rx, Range ry, int resolution)**
Draws all the functions in the collection in a GUI window using the
given parameters for the GUI windo and the range & resolution
parameters:
width - the width of the window - in pixels
height - the height of the window - in pixels
rx - the range of the horizontal axis
ry - the range of the vertical axis
resolution - the number of samples with in rx: the X_step = rx/resulution

**drawFunctions(String json_file)**
Draws all the functions in the collection in a GUI window using the given JSON file (by object GUIparameters)
parameter json_file - the file with all the parameters for the GUI window. 
Note: is the file id not readable or in wrong format should use default values. 
