### Error: The project file that was selected failed to load.
We're using Scratch 3.0 which is pre-release and a bit buggy. Sometimes the save gets corrupted. Here's how to avoid that, and recover your file if it does get corrupted:

- If you somehow insert null values into a list or variable then save your project, it will be broken.

General strategy for recovering the file:

1. Hit F12 in your browser to view the javascript console and read the error that appears when you try to upload the broken file. It will look something like this:
```
gui {"validationError":"Could not parse as a valid SB2 or SB3 project.","sb2Errors":[{"keyword":"required","dataPath":"","schemaPath":"#/required","params":{"missingProperty":"objName"},"message":"should have required property 'objName'"}],"sb3Errors":[{"keyword":"type","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/definitions/stringOrNumber/oneOf/0/type","params":{"type":"string"},"message":"should be string"},{"keyword":"type","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/definitions/stringOrNumber/oneOf/1/type","params":{"type":"number"},"message":"should be number"},{"keyword":"oneOf","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/definitions/stringOrNumber/oneOf","params":{"passingSchemas":null},"message":"should match exactly one schema in oneOf"},{"keyword":"type","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/oneOf/1/type","params":{"type":"boolean"},"message":"should be boolean"},{"keyword":"oneOf","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/oneOf","params":{"passingSchemas":null},"message":"should match exactly one schema in oneOf"}]}
```
2. Your sb3 is really a zip file, so unzip it and look inside project.json. 
3. Search for the variable name mentioned in the error message (in this example it was xWn5EppiH.9NKPVF, yours will be different) and see if there's anything funky saved in it, and manually make a fix. For a list, you could delete the list items. For a variable, you could set it to "". 
4. Then put the fixed version of project.json back in the zip and try uploading again.
