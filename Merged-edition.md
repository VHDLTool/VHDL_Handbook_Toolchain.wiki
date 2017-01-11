To create a merged edition:
* The `src_handbook` directory must contain more than 1 handbook (each one stored in separate folders),
* The `ant.properties.xml` shall be updated as follows:
  * The property `project.list` shall contain the list of the handbook to merge (`src_handbook` sub folders separated by a coma). The first element of this list is the main: for example, its xsd will be used for all handbooks; by default STD handbook is preferable as first handbook. For all duplicated file names in handbook, only the file from the first handbook in the list will be kept.
  * The property `file.handbookPDF_name` may be updated to have a file name in accordance with its content.
  * The property `file.subtitle_edition` may be updated in order to get a subtitle in accordance with the handbook content.
  * The property `file.export_std_rules_pdf` shall be set to _true_: it means that standard rules are taken.
  * The property `file.export_custom_rules_pdf` shall be set to _true_: it means that custom rules are taken.