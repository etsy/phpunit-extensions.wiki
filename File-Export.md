This is a tutorial for using the FileExport PHPUnit extension.

## Comparing large data elements

Unit testing can be painful.  Building robust tests is time consuming, particularly when looking at large data structures.  If only there was some way to automate the building of assert statements.  This extension may help you.  Rather than trying to break apart a large object or array, you can simply make the call:

```
$this->assertExportCompare($whatever);
```

This will compare the var_export of the element against a previously saved file.  

## Initial configuration

To use the file export class, extend the abstract class:

```
require_once('YOUR-PATH/PHPUnit/Extensions/FileExport/FileExportCompare.php')

namespace TopName\SubName;

class ExampleTest extends PHPUnit_FileExport_TestCase {
    public function test_getCaseOverview() {
        $this->oSomeObj = new Whatever();
        $this->assertExportCompare($this->oSomeObj->getCaseOverview());
}
```

## How to save exported elements

There are two command-line options for saving the export files:

- *--save-exports* - save the export files for one method
- *--save-all-exports* - save all the export files for all methods

It's recommended that you use *--save-exports* so that you can carefully compare you results.  Saving all the exports at one time could allow you to overlook any issues.

This options must be placed *after* any standard PHPUnit options.  For example:

```
phpunit --filter test_getCaseOverview Example.uut.php --save-exports
```

The files are saved in a subdirectory named *phpunit_exports* in the same directory where phpunit is run.  A subdirectory with name of the class is created inside of *phpunit_exports*.  If the class uses PHP namespaces, the directory includes the namespaces separated by hyphens (to avoid the inane use of backslashes).   

```
phpunit_exports/TopName-SubName-ExampleTest/test_getCaseOverview.1
```

The file simply contains the contents of *var_export* for that given variable.  The file name has an index which will increment with each call to  *assertExportCompare* in a method.

### When the assert fails

The export assertion takes the output of the variable via var_export, saving it to a temporary file, and comparing the output to the export file via shell call to diff.  When it fails, you would see something like this:

```
1) TopName\SubName\ExampleTest::test_getCaseOverview
Export file: phpunit_exports/TopName-SubName-ExampleTest/test_getCaseOverview.1
Differences found between exported file and variable
--- Exported file
+++ Actual variable
```

## Typical work flow

### Build your test methods

Extend your class like the example above, and build your test methods as normal.  Whenever you hit a complicated structure, call *assertExportCompare*.  Often there are dynamic elements to the structure that should be unset first, so that you are only comparing parts of the structure *that will be the same with every call to phpunit*.

### Save the export files

Save your export files with either --save-exports or --save-all-exports. To be methodical, you normally would use the *--filter* option to select the method and *--save-exports* at the end to save the export files.

### Review the exported files

This is a critical step.  Look carefully at the output of the exported file, and review every element.  If there are any problems, fix your code and save again.

### Run phpunit without exporting files

If you are exporting to a file, *assertExportCompare* will not fail.  It's only actually testing when comparing against the exported file.

### Fixing problems

If a difference is found and an exception is thrown, investigate the problem, fix your code and, if necessary, save your exported files again.  

## Export file backups

When saving export files, if difference is discovered between the old and new exports, the old export files are saved in a backup directory that includes the date and time in the directory name.  If no differences are found, the backup export files are removed.  