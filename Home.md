Braindump: Tuesday Meeting (November 3rd)
* grabbing
  * constraints on grabbing
  * preview
  * zoom-effect when resting w/o dropping (chrome mobile zoom)
* magnifier glass as example for meta object
  * try out handling of meta-objects
  * example: 'toolbox' that allows moving objects
  * explicitly non-usable, so it does not stick ;)
  * magnifying glass, joystick, ...
* shadow dom abstraction
  * synchronization/change listener for persisting the page + collaborating
  * mutation observer usable? -> yep

Braindump: Morphic Abstractions
* grabbing <=> manipulating DOM structure (aka setting relative positioning)
* dragging <=> manipulating (aka setting) absolute position

Braindump: Shadow DOM utilization
... whatever 'part' stands for
* each instance of a 'part' sits in shadow DOM, to keep DOM clean.
* host only stores reference to version and name of 'part'

Persisting/representing morphs
* morph can be fully described by an html template (including lively4scripts)
* template can be loaded from somewhere
* morph-object is reconstructed using the template
* actual morphs can be created from morph-object and attached to dom