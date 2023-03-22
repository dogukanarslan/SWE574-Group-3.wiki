Wikidata implementation is quite straightforward in Django. A request must be sent to wikidata url with predefined parameter set.

Before implementing the wikidata database, "Requests Python Package" must be installed with the following command in the terminal: `pip install requests`

To update to the latest version: `pip install --upgrade requests`

After creating an requirements.txt file in the same directory including requests command, a basic code, where wikidata database can be used to search queries, can be written as follows :
```ruby
import requests
url = "https://www.wikidata.org/w/api.php"
while True:
    query = input("Search a query : ")
    if query == "quit":
        break
    else:
        params = {
        "action" : "wbsearchentities",
        "language" : "en",
        "format" : "json",
        "search" : query 
        }
        try:
            data = requests.get(url,params=params)
            print(data.json()["search"][0]["description"])
        except:
            print("Invalid Input try again !!!")
```
Source: https://github.com/learn-tech-trends/wikidata-api

![image](https://user-images.githubusercontent.com/115401843/227009609-afcab945-f748-4c52-a2ba-0cf8e47cfb87.png)
