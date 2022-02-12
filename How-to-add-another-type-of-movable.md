JSettlers calls all types of moving objects (settlers, ship and in the future siege engines) movables.

## General Steps
These are the most important steps:
1. Every movable must have their own value in EMovableType. All options should be self explanatory.
2. The new movable type must be added to the big switch case statement in Movable.chooseMovableClass().
3. Usually the movable needs a new subclass of Movable. It should be placed in the jsettlers.logic.movable package or a suitable subpackage.
Usually building workers can just be implemented via SimpleBuildingWorkerMovable.
4. Every movable type has to have its own behaviour tree. It should be assigned via a call to MovableManager.registerBehaviour() in a static block. Please note that creating the behaviour tree usually is the the most complex part of implementing a new movable.
5. You must also explicitly assign a set of images to every animation that you are using in the behaviour tree.
WALKING and NO_ACTION should always be assigned and usually also BEND_DOWN and RAISE_UP.
This is done via movables.txt if the animations are in the same location for every civilisation or the movable is unique to one civilisation.
If the movable is present in every civilisation its animations should be assigned in their respective movables-<civilisation>.txt file.
The MovableModelWindow and DatFileViewer are tools to assist you in choosing the correct animation.
6. Also consider adding your movable to:
   - EOriginalMapSettlersType
   - ToolSidebar
   - SettlersStatisticsPanel.calculateGenericWorkersCount()
   - **TODO** add more references

## Rendering
If you need custom rendering for your movable you should create a new subclass of IGraphicsMovable for your movable type. Rendering is done in MapObjectDrawer.draw(IGraphicsMovable) and usually also MapObjectDrawer.drawMovableAt(). Please be aware that requiring an existing type of map objects to implement a specific interface can lead to **many side effects** that would justify a wiki entry of its own.