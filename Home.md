# Welcome to the KFNEXUS.github.io wiki!

This page serves as an introduction as how to use the source code and edit it.

First of all, in order to publish any changes to the javascript code, you'll need to have _Grunt_ installed. There are many guides on how to do so, but I can recommend this one: [Installing grunt](http://gruntjs.com/installing-grunt)

Once this is done, you can check in the root directory - where the _Gruntfile.js_ is located - if you have a working version of _Grunt_ or you need to install some more depedencies. In the second case, just google the missing pieces and install them accordingly.

If you have a working _Grunt_ installation, you should always use the tool to create the files for you.

The directory structure structure is almost self explanatory:
* **src** holds the source files - like javascript and JSON data files - and should be the one to use for editing or adding content or functionality
* **staw-utopia** holds the - via _Grunt_ - generated files and should not be edited as the changes to those files will be overwritten the next time _Grunt_ is used

It's also a good idea to install or use a JSON prettifier (like the [JSTool](http://www.sunjw.us/jstoolnpp/) for Notepad++), because the generated data.json file is not very readable when written by the _Grunt_ tool.

In addition the _grunt-utopia-data_ plugin is needed. It can be found at [grunt-utopia-data on GitHub](https://github.com/ComaToes/grunt-utopia-data).

The installation command should be 
   _npm install grunt-utopia-data --save-dev_