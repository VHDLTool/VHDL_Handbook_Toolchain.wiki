The customizations are done with `ant.properties.xml` file

### Post installation customization

following lines from the end of `ant.properties.xml` file may need to be updated after installation:
       
	<!-- docbook stylesheet -->
	<property name="docbook.xsl.dir" value="${folder.stylesheet}/docbook" />
	<property name="fo.stylesheet" value="${docbook.xsl.dir}/fo/docbook.xsl" /> <!-- FO stylesheet for docbook -->
	<!-- ============================================================================= -->
	<!-- Libraries path -->
	<!-- ============================================================================= -->
	<property name="saxon.lib.dir" value="${folder.home}/lib/SaxonHE9-7-0-10J" />
	<property name="fop.home" value="${folder.home}/lib/fop-2.1" />

* for the property `docbook.xsl.dir`: set it to the directory under `stylesheets` folder which contains the docbook. If there is no subdirectory `fo`, all the subdirectories from `stylesheets` to `fo` directory shall be added.
* for the property `saxon.lib.dir` : set it to the directory under `lib` folder which contain Saxon. If there is no subdirectories `doc` and `notices`, all the subdirectories from `bin` to these directories shall be added.
* for the property `fop.home` : set it to the directory under `lib` folder which contain fop. If there is no subdirectory `build`, all the subdirectories from `bin` to `build` directory shall be added.

### Customization for execution

following lines from the begin of `ant.properties.xml` file may need to be updated for execution:

<!-- ============================================================================= -->
	<!-- Main parameters -->
	<!-- ============================================================================= -->
	
	<!-- List of projects: The first project has prioriy for XSD file (and other duplicate filenames) -->
	<property name ="project.list" value="STD" /> <!--String containing the list of project to use for the PDF.
	                                                      Projects are separated by a coma (no space) (for example value="STD,CNE" )
														  Each project is a subfolder of src_handbook folder (set ind property "folder.src") -->
														  
	<property name="file.handbookPDF_name" value="handbook_STD_Edition" /> <!-- Final name of the handbook, without extension .pdf -->
	<property name="file.subtitle_edition" value="Standard Edition" /> <!-- Subtitle of PDF to indicate Standard Edition or Custom Edition Information -->
	<property name="pdf.enable.sonarqube" value="true" />  <!-- This parameter enable or disable the export sonarqube part in the pdf -->


* the property `project.list` shall contain all handbooks directories that will be taken for the PDF creation. The handbooks are separated by a coma. 

Note: **In case of duplicate filenames (case of `handbook.xsd`), the files of the first project are taken.**

For the default list: "STD,CNE", the used xsd file is the STD one.

* the property `file.handbookPDF_name` is the file name of final PDF handbook.
* the property `file.subtitle_edition` contains the subtitle which will appear as subtitle on first page of the created PDF (just under the title **DESIGN AND VHDL HANDBOOK FOR VLSI DEVELOPMENT**).
* the property `file.enable.sonarqube` displays (or not) in the PDF the table including sonarqube information. 