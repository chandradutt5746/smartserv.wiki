import json
from pprint import pprint

with open('C:\\Users\\chandradutt patel\\Desktop\\Practice\\data structures\\smartserv\\assignment.json') as json_file:
    data = json.load(json_file)
 
    # Print the type of data variable
    print("Type:", type(data))
 
    # Print the data of dictionary
    print("\products:", data['products'])


# Closing file
f.close()