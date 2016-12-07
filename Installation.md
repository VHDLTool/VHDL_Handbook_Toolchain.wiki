1- First, you need to download all [dependencies](dependencies).

2- Then, on eclipse, import the [handbook toolchain structure](https://github.com/VHDLTool/VHDL_Handbook_Toolchain):

* Click on File / Open Projects from File System...

 ![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/menueclipseopenfromfilesystem.jpg)

* Select the handbook toolchain directory

![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/openprojectfromdirectory.jpg)

* Click on Finish button

* Eclipse content shall be as in following image:

![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/eclipsefirstcontent.jpg)

3- After this step the tools shall be installed

3-1- Saxon installation

Just drag the saxon directory from an explorer and drop it in eclipse on the `lib` folder.

Eclipse, then will ask if you want to copy or to link. Choose your favorite option and click on OK button.

3-2- Fop installation

Just drag the fop directory from an explorer and drop it in eclipse on the `lib` folder.

Eclipse, then will ask if you want to copy or to link. Choose your favorite option and click on OK button.

3-3- Docbook installation

Just drag the docbook directory from an explorer and drop it in eclipse on the `stylesheets` folder.

Be carreful: the handbook directory shall contain directly the subdirectory `fo` (no intermediate folders).

Eclipse, then will ask if you want to copy or to link. Choose your favorite option and click on OK button.

On eclipse rename this folder as `docbook` (when the folder is selected, to rename it, just press **F2** key).

4- Now, we need to put the handbook sources on the project

Just drag all the VHDL rules directories you need from an explorer and drop them in eclipse on the `src_handbook` folder.

Eclipse, then will ask if you want to copy or to link. Choose your favorite option and click on OK button.

**After this installation you should have following content in eclipse (except for handbooks):**

![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/finaleclipsecontent.jpg)

_Before running the application, you may need to [customize](customization) it_
