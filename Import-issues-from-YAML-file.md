This plugin allows you to import requirements from a YAML file and convert them to issues.

## Import requirements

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