The execution of this toolchain can be done in eclipse or directly with ant tool (not tested).

### Running on eclipse

* For the first run:
	Right click on `build.xml` file (under project root) and select Run As / 2 Ant Build...
	
	![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/menurunas.jpg)
	
	On the Edit Configuration window (Targets tab), select the item `build-docbook` by checking it, as shown bellow
	
	![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/runconfiguration.jpg)
	
	Click on Run button
	
	When the buid has ended check the result by refreshing the project root (**F5** key or right click / Refresh on project root).
	
	The new created handbook is on `output` folder
	
* If the chain tool has already run:
	
	Right click on `build.xml` file (under project root) and select Run As / 1 Ant Build

	When the build has ended check the result by refreshing the project root (**F5** key or right click / Refresh on project root).
	
	The new created handbook is on `output` folder
	
### Running with ant (not tested)

On command line, in the project directory (folder where `build.xml` is) at the prompt, execute:

`ant build-docbook`

When the buid has ended check the result by refreshing the project root (**F5** key or right click / Refresh on project root).

The new created handbook is on `output` folder