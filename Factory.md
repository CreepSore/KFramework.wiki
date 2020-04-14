# 🏭 Factory

The factory currently contains only 3 Functions:
  - [getDefaultHookManager()](getDefaultHookManager-/-getDefaultHookManager)
  - [getDefaultHackManager()](getDefaultHookManager-/-getDefaultHookManager)
  - [cleanup()]()

## getDefaultHookManager / getDefaultHackManager
These functions use a singleton-generation to provide the managers. 

## cleanup
This function should be called before the DLL unloading. It handles the deletion of the default Managers, so no there are no memory-leaks!
