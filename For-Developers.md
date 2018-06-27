This section intends to give people, who wants to contribute to the symbolist project, informations and advices about how to develop, compile or write documentation for the project.

## Menu
* [Project's architecture](#project-s-architecture)
* [Setting up the developing environment](#setting-up-the-developing-environment)
* [Development guidelines & coding styles](#development-guidelines-coding-styles)
* [Writing and generating documentation](#writing-and-generating-documentation)

## Project's architecture
Here is described the architecture of the symbolist project.


## Setting up the developing environment
For now the development, and deployment of the symbolist software have been executed on the macOS platform only. Therefore, the following instructions about how to set up the working environment for symbolist are described only for the macOS platform. However, in the future, instructions for the setting of symbolist in other platforms will be added.   

### MacOS 
The following configuration have been tested in macOS Sierra (v.10.12.6). Please, do follow each one of the steps described below in order to set the working environment for symbolist.

## Development guidelines & coding styles

## Writing and generating documentation

SYMBOLIST uses the Doxygen tool to write and generate the code documentation. The next sections presents how to install Doxygen and how to use it, and in addition, how to write block comments so they could be integrated in the docs.

### DOXYGEN :

The Doxygen program enables the automatic generation of documentation following 
the instructions contained in the configuration file (the Doxyfile).
To generate the doc, download the Doxygen binary corresponding to your OS at http://www.stack.nl/~dimitri/doxygen/download.html.
When the download is completed, add the binaries to your PATH variable :
```
export PATH=$PATH:/Applications/Doxygen.app/Resources
```

Go to the Doxygen directory under your local symbolist repository, then launch the doxygen command :
```
cd /path_to_your_local_repo/Doxygen
doxygen Doxyfile
```
This will create an html directory and with it generate all documentation files.

### Writing block comments for documentation :

Doxygen supports the javadoc style for documentation's block comments.
All block comments beginning strictly with /** will be considered as
documentation comments.
These blocks can precede all elements of a class definition : class name, fields, constructors, methods... 
Comments for documentation must be written in the **header files**.
Here is an example of block comment for the documentation of a class method 
presented in the Oracle's website, on the page [How to Write Doc Comments for the Javadoc Tool](http://www.oracle.com/technetwork/java/javase/tech/index-137868.html):
```java
/** 
* Draws as much of the specified image as is currently available
* with its northwest corner at the specified coordinate (x, y).
* This method will return immediately in all cases, even if the
* entire image has not yet been scaled, dithered and converted
* for the current output device.
*
* @param img       the image to be drawn
* @param x         the x-coordinate of the northwest corner
*                  of the destination rectangle in pixels
* @param y         the y-coordinate of the northwest corner
*                  of the destination rectangle in pixels
* @param observer  the image observer to be notified as more
*                  of the image is converted.  May be 
*                  <code>null</code>
* @return          <code>true</code> if the image is completely 
*                  loaded and was painted successfully; 
*                  <code>false</code> otherwise.
* @see             Image
* @see             ImageObserver
* @since           1.0
*/
public abstract boolean drawImage(Image img, int x, int y, 
                                      ImageObserver observer);
```                                      
