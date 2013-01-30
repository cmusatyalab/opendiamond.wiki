# ImageJMacros

This is a short document explaining how to write an ImageJ macro for Diamond.

# Examples
You can browse many macros [here](https://github.com/cmusatyalab/imagej-macros).

# Quick Overview
ImageJFind allows you to run ImageJ macros against a Diamond repository. The images are run one by one against your macro, and results are returned. You can write macros in the old ImageJ macro language, or JavaScript. You can set Diamond attributes as well.

# JavaScript or ImageJ Macro?
Both the old ImageJ macros and JavaScript are allowed. JavaScript has certain advantages, see http://rsbweb.nih.gov/ij/developer/javascript.html#pros-cons.

JavaScript is recommended in general for ImageJ in Diamond, since in the future it should be easier to generate and parse than the ad-hoc ImageJ macro language.

# Returning Results
At the end of your macro, you must return your result to Diamond. Assuming you have your integer result stored in `result`, do:

#### JavaScript

    IJ.run("Diamond Filter", "expr=" + result);

#### ImageJ Macro Language

    run("Diamond Filter", "expr=" + result);


# Setting Attributes
To set an arbitrary Diamond attribute, do this:
#### JavaScript

    Packages.ijloader.IJLoader.writeDiamondAttribute("attribute-name", attributeValue);

#### ImageJ Macro Language

    call("ijloader.IJLoader.writeDiamondAttribute", "attribute-name", attributeValue);

# Minimal Example
This is a minimal example in JavaScript:
	
    // get image dimensions
    var img = IJ.getImage();
    var w = img.getWidth();
    var h = img.getHeight();
	
    // write out dimensions as attributes
    Packages.ijloader.IJLoader.writeDiamondAttribute("width", w);
    Packages.ijloader.IJLoader.writeDiamondAttribute("height", h);
	
    // write out area as result
    IJ.run("Diamond Filter", "expr=" + (w * h));

# Creating a Predicate

To use the ImageJ macro in HyperFind, it must be bundled into a predicate:

    diamond-bundle-imagej -o output.pred -n "Predicate display name" macro.txt [supporting-files...]

The `.pred` file can then be installed into a HyperFind predicate directory or dragged into the HyperFind window.