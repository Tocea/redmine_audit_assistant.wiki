This plugin allows you to import requirements from a YAML file and convert them to issues.

## Import issues

Example of YAML file that can be imported :

```
---
requirements:
 - name: My Awesome Issue
   description: A very important awesome issue
   charge: 9.5
   type: my_tracker
   children:
    - name: My Awesome Sub-Issue
      description:
      charge: 9.5
      type: my_tracker
```

## import issues into a project's version

If you want to create the issues in a specific project's version. You can select the version from the IHM or you can also indicate a version in the YAML file. If the version doesn't exist, it will be automatically created.

Example of YAML file with a version:
```
---
version:
 name: My Version
 date: 20/04/2015

requirements:
 - name: My Awesome Issue
   description: A very important awesome issue
   charge: 9.5
   type: my_tracker
```