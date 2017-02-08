# LESS
BlankE uses [LESS](http://lesscss.org/) for styling. 

To use these classes in a less file add the following to the top of the file:
```less
@import "imports";
```

Here are some UI classes I made:

### Window, Selection
```less
.no-select // prevents text/elements from being selected. useful for links and draggable element

.win-drag // allows user to drag the window by this element
.win-nodrag // opposite of .win-drag
```

### Text
```less
.ui-header // makes text big and bold like a header. good for lists
```

### Buttons
```less
.ui-btn-group // a soft-colored container for .ui-button. usually used to group multiple buttons
.ui-button // parent class for -sphere/-rect. use those instead of this class. example usage can be found below
    .ui-button-sphere // spherical button for mdi icons
    .ui-button-rect // rectangle button for text
```
Example MDI Icon Button Usage
```html
<button class="ui-button-sphere">
    <i class="mdi mdi-folder"></i>
</button>
```

### Input
```less
.ui-select // for <select> element
.ui-input // for <input> element. specifically text and number input
.ui-checkbox // for <input> type checkbox. example below
.ui-file // file input. this one is kind of underdeveloped
.ui-input-group // container for <label>/<input> combination
```
Example .ui-checkbox 
```html
<div class="ui-checkbox">
    <input type="checkbox">
    <i class="mdi mdi-minus"></i>
</div>
```

### ???
```less
.ui-text // don't remember what this is for. might be input
```

# Javascript API
"classes" used to interact with the IDE.

## b_library
properties
```javascript
    objects // contains all items currently in the library, below are the object types
        entity {name, code_path}
        image {name, path}
        spritesheet {name, img_source, parameters}
            parameters {frameWidth, frameHeight, frameMax, margin, spacing, speed}
```
methods
```javascript
    void setBackColor(color)
    void reset()
    String addConstant(name)
    void removeCnstant
    Object add(type)
    void delete(uuid)
    Object getByUUID(type, uuid)
    String getTypeByUUID(uuid)
    void resetHTML(uuid)
    String rename(uuid, new_name)
    void addFolder(sel_location)
    ...
```