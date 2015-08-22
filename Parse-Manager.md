# Parse Manager

The responsibility of the Parse Manager is obtain a set of data in function of some parameters selected by the user.
This set of data the most important of Parse Manager is the module [Parse.py](https://github.com/LiquidGalaxyLAB/ViewYourData/blob/master/VYD_Project/VYD/Utils/ParseManager/Parser/Parser.py), this is an abstract object and has the specification of the functions for implement in function of the type of file.

If you want to create a new parse, you need to follow the instructions of the Parse.py and add the new type of file in the [parse_manager.py](https://github.com/LiquidGalaxyLAB/ViewYourData/blob/master/VYD_Project/VYD/Utils/ParseManager/parse_manager.py) in the function parse.