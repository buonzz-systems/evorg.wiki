How Evorg stores each event in ElasticSearch is by following this convention for index name

**evorg-events-[app id]-[ event name]-[version]-[Year].[Month]**

* everg-events is a prefix to easily distinguish all indices that belongs to evorg
* app id - is a unique id for each application in case you have many similar sites that needs their data to be partitioned. usually the domain name of the site or just a numeric id
* event name - is the event name, such as click, impression or join
* version - is being used to easily modify and re-index the index in case you have to add fields, change data types. 
* Year - partitions the index by year
* Month - partitions the index by month

samples

```
evorg-events-mysite-clicks-v1-2016.12
evorg-events-123-impressions-v2-2017.01
```
