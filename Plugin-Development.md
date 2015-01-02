ChatBlocks is 100% plugin based. While there are some basic plugins included, the real power of the software is the ability to customize with new third-party plugins.

### Making a Plugin

ChatBlocks is built on the .NET framework, so plugins are pre-compiled DLLs. There's an example plugin project included with the source code to help you get started. While your plugin can do anything you could possibly imagine, your plugin's class will need to implement the IPlugin interface. This serves as the plugin contract so that ChatBlocks knows how to work with your code. Implementing the interfaces requires a few fields and a couple methods.

Field | Type | Description
------|------|---------
`Name` | String | The human-readable name of your plugin.
`Version` | Float | Version number of the plugin. If multiple plugins with the same name or loaded, only the one with the highest version number will be used by default.
`UsesBlock` | Boolean | Not all plugins have to have their own GUI blocks. Return True if you are going to generate a GUI block.

Method | Return Type | Description
-------|-------------|------------
`Update` | Void | Executed periodically on a timer. This method should update all internal logic of your plugin.
`BuildBlock` | GroupBox | If your plugin uses a GUI block,construct it here as a WinForms GroupBox object and return it so that it can be rendered. Make sure to register all your event listeners.