* Convert **str** which holds a json structure e.g: ```s = {\n  "_class" : "hudson.model.FreeStyleProject",\n  "actions" :[1,2,3]\n}``` to a **dict** which is a pretty json use :`json.loads(s)`   

json as str --> json.loads(str) --> json as dict