<b>Viewpart creation</b>
1. Create Viewpart function by template below.

    ```javascript
function NewViewpart()
{
  // prefix should specify type like 'common.', 'diagram.' etc. used to control viepart visibility by perspective
  //"New viewpart" - Name displayed on top, optionally use resource string from messageBundle.js
  createViewPart(this, "prefix.name", "New viewpart");
  //
  this.isVisible = function(documentObject, callback)
  {
      //Check if view part is visible for documentObject
      //Should be fast, without server queries. Otherwise viewpart can be missed or duplicated.
      //If viewpart class is instantiated, this method is called for all documents on opening.
      //Usually check document type, e.g. (documentObject != null) && (documentObject instanceof Diagram)
  };
  this.explore = function(documentObject)
  {
      //Called on new document opening, after isVisible returned true
      //Init some document-specific variables here
  };
  this.show = function(documentObject) //[Optional]
  {
      //Called on new document opening and on switching between viewparts
  };
  this.save = function() //[Optional]
  {
      //Called on switching between viewparts, right before this viewpart will be hided and anpther one shown
  };
  this.initActions = function(toolbarBlock)
  {
      //init buttons and append to toolbarBlock in upper left of the viewpart
      //this.runAction = createToolbarButton("Run", "run.gif", this.runActionClick);
      //toolbarBlock.append(this.runAction);
      //this.stopAction = createDisabledToolbarButton("Stop", "stop.gif", this.stopActionClick);
      //toolbarBlock.append(this.stopAction);
  };
  }
    ```
2. Place it to type- or plugin-specific viewparts file, it will be loaded by demand if element of specified type is first opened. [Optional, can be placed anywhere else] 
Currently available files:
`
/BioUML/src/ru/biosoft/server/servlets/webservices/webfiles/lib/viewparts.js
/BioUML/src/ru/biosoft/server/servlets/webservices/webfiles/lib/viewpartsBsa.js
/BioUML/src/ru/biosoft/server/servlets/webservices/webfiles/lib/viewpartsDiagram.js
/BioUML/src/ru/biosoft/server/servlets/webservices/webfiles/lib/viewpartsOptimization.js
/BioUML/src/ru/biosoft/server/servlets/webservices/webfiles/lib/viewpartsPathfinder.js
/BioUML/src/ru/biosoft/server/servlets/webservices/webfiles/lib/viewpartsPlot.js
`
3. Instantiate in method like initDiagramViewParts() (usually it is top method of viewparts*.js file.)