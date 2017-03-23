# What it it?
BlankE Kit is a javascript/css framework that aids in my development of this IDE. It includes the following:
* GUID Generator
* string hasher
* UI things
    * pop up modal
    * form creator

It is being actively developed while I work on any projects involving javascript/css. Eventually it will become a separate project that can be used in any web-based project.

# Functions
```javascript
    string guid() - returns a randomly generated Globally Unique Identifier
    String str.hashCode() - returns a hashed version of 'str'
```

# UI things
```javascript
    void blanke.showModal(string html_body, Object choices)
```
**html_body** the message displayed in the body of the modal (Ex. "Do you want to save?")

**choices** Object containing possible choices the user can make and their associated callback functions. Example:
```javascript
{
    "yes": fn_yes,
    "no": fn_no,
}
```
More choices will be added later.

```javascript
    void blanke.createForm(string selector, Object input_info, Object input_values, Function onChange)
```
This creates an input form.

**selector** the element to put the form in.

**input_info** contains info on what kind of inputs are in the form. Explained farther below.

**input_values** values to fill in the form. Can be a blank Object {}. Filled object is like an associative array {name: value}.

**onChange** function called whenever a value in the form changes. Gives the following parameters:
* **type** type of input that was changed
* **name** value of the label associated with input. Any part of the name in brackets `[]` will not be shown in the label.
* **value** value of changed input
* **category** the category that the input belonged to

## Form input types
**input_info** has the following format:
```javascript
{
    "general": [
        [type:"", text:"", name:"", default:"", tooltip:"", other args...],
        [...],
        [...]
    ],
    "other_settings": [
        [...]
    ],
}
```
**types** of inputs and their **other args**:
* number: min, max, step
* select: options[]
* button: function()
* file (not 100% usable/reliable, still a WIP)
* bool: _none_
* text: _none_
* password (encrypted when saved to file)