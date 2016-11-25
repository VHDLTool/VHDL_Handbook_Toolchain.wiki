Style sheets are delivered in order to read xml files from LibreOffice calc. The xml files are: 
* xml handbook,
* rules logs,
* tools logs
* synthesis

Each style sheet is made for one kind of xml file, it can't be used to open other xml files.

LibreOffice can be downloaded [here](https://fr.libreoffice.org/download/libreoffice-stable/). For testing the stylesheets, version 5.2.2.2 was used.

### Install stylesheets

- Open LibreOffice Calc,

- Open XML Filter settings window (Tools / XML Filter Settings... menu):

![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/OOfiltersettingsmenu.jpg)

Following window should be displayed:

![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/OOxmlfiltersettings.jpg)

- Add a new Filter setting (button New),

Following window should, then, be displayed:

![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/OOnewfiltergeneral.jpg)

- On general tab:

  + Set filter name (for example *handbook*).
  
  + Set Application to *LibreOffice Calc (.ods)*.
  
  + Set Name of file type (for example *handbook*). This name is the one used in File / Open dialog box.
  
  + File extension shall be kept (*xml*).
  
  + Comments can be added.

- On Transformation tab:

![Image not found](https://github.com/VHDLTool/VHDL_Handbook_Toolchain/wiki/resources/OOnewfiltertransformation.jpg)

  + Set the DocType (for example *handbook*).
  
  + Choose the XSLT for export: The `LibreOfficeExport.xsl` file in this deliver for the handbook.
  
  + Choose the XSLT for import: The `ImportLibreOffice.xsl` file in this deliver.

  + If a template is delivered, set it in the Template for import field.
  
These filters don't need XSLT 2.0 processor, then, the check box can be left unchecked.

## Open and save handbook

When opening a file, on calc, select, on file type, the `handbook (*.xml)` (name given the filter file type field) in choice and then choose the file.

When saving the file, select  this `handbook (*.xml)` type.

Note: **_The saved handbook doesn't keep the comments from the original docbook._**

## License

The handbook is published under the GNU GPLv3 license, available in the LICENSE file.
