The handbook execution can be called with parameters to define properties.

A property has been defined to be used: the property file name. Default value is `ant.properties.xml`

If you want to have many configuration, you can copy this file, change parameters and call ant with this new file.

To do this:

	Right click on `build.xml` file (under project root) and select Run As / 2 Ant Build...
	
	![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/menurunas.jpg)
	
	On the Edit Configuration window (Targets main), set following Argument:
	
	`-DPropertiesFile=fileName.xml`  where fileName.xml represents the new properties file.
	
	Click on Run button
	
	On logs, a line `==> Using fileName.xml` shall be displayed to confirm that the properties are taken from this new file.
