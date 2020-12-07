### Purpose: A Page for Paul's Wikis

## json tutorial:
```#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Created on Wed Dec  2 21:35:27 2020

@author: pauladkisson

Purpose: JSON Tutorial
"""

#Note: JSON stands for JavaScript Object Notation
import json
import requests

people_string = '''
{
     "people": [
     {
         "name": "John Smith",
         "phone": "123-123-1234",
         "emails": "yomama@gmail.com",
         "has_license": false
     },
     {
         "name": "Jane Doe",
         "phone": null,
         "emails": "yodaddy@gmail.com",
         "has_license": true
     }
   ]
}
'''

data = json.loads(people_string)
print(data)
print(type(data))
#json object is basically a dictionary
for person in data['people']:
    print(person['name'])

#How to dump a python object into a json string
for person in data['people']:
    del person['phone']

new_string = json.dumps(data, indent=2, sort_keys=True) #extra parameters just clean up the string to make it look nice
print(new_string)

#reading and writing from/to .json files
with open('people.json', 'w') as p:
    json.dump(data, p) #writes people_string to people.json file
    
with open('people.json') as p:
    data = json.load(p) #loads from the json file

for person in data['people']:
    print(person["emails"])
    

#Using a real-world example
r = requests.get('https://tools.learningcontainer.com/sample-json-file.json')
data = r.json()
print(data)
print(json.dumps(data, indent=2))
```

## requests tutorial
```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Created on Wed Dec  2 20:51:29 2020

@author: pauladkisson

Purpose: Requests Library Tutorial
"""


import requests
r = requests.get("https://xkcd.com/353")

#print(r) #prints the status number
#print(dir(r)) #prints all the attributes that are available for r
#print(help(r)) #prints detailed explanation of attributes that are available
#print(r.text) #prints html of website

r = requests.get("https://imgs.xkcd.com/comics/python.png")
with open('comic.png', 'wb') as f:
    f.write(r.content) #writes image to a file
    
print(r.status_code)  #prints status code
print(r.ok) #returns True if status code is ok, False otherwise

#Using httpbin site...
payload = {'page':2, 'count':25}
r = requests.get("https://httpbin.org/get", params=payload) #requests lets you pass in arguments as a dictionary
print(r.text)
print(r.url)

payload = {'username':'corey', 'password':'testing'}
r = requests.post("https://httpbin.org/post", data=payload) #can also post things to a website
print(r.text)

#can also use json method
r_dict = r.json()
print(r_dict)

#can also do put requests in the same manner
#can also authenticate with requests
r = requests.get('https://httpbin.org/basic-auth/myUser/myPassword', auth=('myUser', 'myPassword'))
print(r)
print(r.text)

r = requests.get('https://httpbin.org/basic-auth/myUser/myPassword', auth=('myUser', 'wrongPassword'))
print(r)

#if you're worried about not getting a response in time, you can use a timeout
r = requests.get('https://httpbin.org/delay/1', timeout=3)
print(r)
r = requests.get('https://httpbin.org/delay/6', timeout=3)
print(r) #throws error if it takes too long
```

## WormWiring Function Progress
```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Created on Wed Dec  2 20:34:38 2020

@author: pauladkisson

Purpose: Pulls Data from WormWiring Site and stores as json file(s).
"""
import requests
import json
import pandas as pd
import networkx as nx

def pull_xl_file(url):
    '''
    Takes a url to an excel file and outputs a list of pandas dataframes.
    Each dataframe corresponds to a sheet in the excel file.
    '''
    r = requests.get(url)
    with open('temp.xlsx', 'wb') as x:
        x.write(r.content)

    ww_file = pd.ExcelFile('temp.xlsx')
    dfs = []
    for sheet in ww_file.sheet_names:
        dfs.append(ww_file.parse(sheet))
    return dfs

def pull_worm():
    '''
    Pulls all the excel files from the Worm Wiring website
    outputs a dictionary, where the keys are the names of the excel files and
    the values are lists of pandas dataframes corresponding to the sheets
    from that file.
    '''
    urls = {'connectome':"https://wormwiring.org/si/SI%205%20Connectome%20adjacency%20matrices,%20corrected%20July%202020.xlsx",
            'syn_adj':"https://wormwiring.org/si/SI%202%20Synapse%20adjacency%20matrices.xlsx",
            'syn_list':"https://wormwiring.org/si/SI%203%20Synapse%20lists.xlsx",
            'cell_lists':"https://wormwiring.org/si/SI%204%20Cell%20lists.xlsx",
            'cell_class':"https://wormwiring.org/si/SI%206%20Cell%20class%20lists.xlsx",
            'class_connectome':"https://wormwiring.org/si/SI%207%20Cell%20class%20connectome%20adjacency%20matrices,%20corrected%20July%202020.xlsx",
            'nerve&ganglion':"https://wormwiring.org/si/Adult%20and%20L4%20nerve%20ring%20neighbors.xlsx"}
    dfs = {file : pull_xl_file(urls[file]) for file in urls}
    
    #Check progress
    for filename in dfs:
        print(filename)
        print(dfs[filename])
    
    return dfs

def worm_wiring():
    pull_worm()
    
worm_wiring()
```