You can use the `xls2modx` command-line utility to export MODX pages to an XLS file.

The process requires 2 steps: first a map file is generated using the `map:export` command.  This defines how the MODX fields and Template Variables (TVs) will map to XLS columns.  Once you have a valid mapping defined in a map file, you can reference this in the `export` command.  Follow along for how to do this.

# 1. Define the Column Mapping

The first step generates a map file (a YML file) which you will use to control how (or if) MODX field names will be mapped to XLS columns: 

`php xls2modx map:export /path/to/export.yml`

Specify where the yml file should be written.  The contents will resemble the following:


    modx2xls:
        id: id
        type: type
        contentType: contentType
        pagetitle: pagetitle
        longtitle: longtitle
        description: description
        # ... etc ...
    Hardcoded-Values:

Comments are included in the file.  The basic syntax is MODX-Field-Name: XLS-Column-Name. 

> **WARNING!** You must indent properly for your YML file to be properly parsed.