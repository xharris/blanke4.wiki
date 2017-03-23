# What is a module?

Modules are objects that can be added to the library when working on a project. For example, there are built-in modules such as _image, spritesheet, audio,_ and _state_. When the user needs to edit something in the library, the corresponding module handles what is added to the workspace and other events.

# Creating a new module

At the moment, modules must be manually added to \src\modules.

Module structure:
```
\src\modules\
     my_module\
          my_module.js
          package.json
          less\
```
**package.json** used for installing npm packages that the module will use. To install a package locally, open a terminal in the module directory and use `npm install package_name --save --prefix .`. The `--prefix .` makes npm install into the directory you are currently in.

**less** folder containing any less files. All less files in here will be imported when the IDE is opened. It has not been tested whether subfolders of this folder will be imported.

# Editing my_module.js
The module is loaded in the IDE the same way a npm package is loaded (using `require()`). 
Certain functions in **exports** will be called within the IDE. Here they are:

```javascript
void exports.loaded()
```
Called when the module is done being loaded into the IDE.

```javascript
Object exports.libraryAdd(string uuid, string name)
```
A new object of type _my_module_ is added to the library with properties **uuid** and **name**(name displayed in library). An object can be returned containing default properties of the object.

```javascript
void exports.onDblClick(string uuid, Object properties)
```
An object in the library of this module type was double clicked for editing. **properties** are the object's properties (ex. image_width, animation_speed, etc...)

```javascript
void exports.onClose(string uuid, Object properties)
```
The editor for the object was closed.

```javascript
void exports.onMouseEnter(string uuid, Object properties)
void exports.onMouseLeave(string uuid, Object properties)
```
Hover-related events that are called whenever the mouse enters/leaves the object's list item in the library. 

```javascript
exports.canvas
```
Phaser.JS canvas instance. Spawned using b_canvas.init(). More documentation on this to be added later.