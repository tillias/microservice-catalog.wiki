There is sample Python scraper available which can import your microservices and their dependencies by invoking [Import API](Import-microservices)

Scraper is located inside /src/main/scraper (source code is [here](https://github.com/tillias/microservice-catalog/blob/master/src/main/scraper/scraper.py))

In order to run scraper please specify where it can download microservice descriptors by editing **/src/main/scraper/.repos** file

Modify _base_url _inside **/src/main/scraper/scraper.py** so it will point to your running _microservice-catalog_ instance

After that simply run it via
`python scraper.py`