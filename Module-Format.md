A module is a lua file which returns a table with a minimum of the four components below.

`module.name:string` the internal name of the module, used to ensure that the module works properly.

`module.dispname:string` the visible title of the module, displayed on the menu.

`module.message():string` the message that is displayed on the main menu. Called once per second while the menu is up, but don't rely on that.

`module.activate()` Called when the user clicks on your module. Setup another GUI here.

The SBCS system will also add to your module with the following components:

`module.modules:table` a table with every module registered to the SBCS system.

`module.api:table` a table with API methods, designed to increase modularity as any implementation of SBCS should implement these.