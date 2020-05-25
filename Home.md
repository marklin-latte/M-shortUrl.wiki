
## Definition Requirement

## Version 1 : Basic

> The version 1 is a basic system. it just can work for requirement. 

![](./imgs/shortenUrl-V-1.png)

### Process

#### Registration

1. Post /shortenUrls api.
2. Encoding the unique ID by base62 parser.
3. Saving the map of origin url and shorten url in mongoDB.
4. Return the shortenUrl

#### Redirection

1. Get /shortenUrls/{shortenKey} api.
2. Finding the origin url on mongoDB.
3. Redirect 302 to origin url.

### Point

#### 1. LongUrl to ShortenUrl

#### 2. Why use Mongodb ? Why don't use MySQL or RDBMS ?

> the system will have a big single table.

Mongodb is scalable than mysql. 

Why ? Mysql have partition and shard table. Why don't use it ?

Mysql partition is shard to multi table on a machine. the machine disk is risk.

Mysql shard table 

#### 3. The Unique ID

There are two method that generate the unique ID.

* MongoDB : get the last ID.
* Redis : maintain distribute global ID.

I recommand to use Redis. because the performance is more than mongoDB.

**Important !! Don't forget redis have probability of loss data**

So if insert shorten key in mongoDB, and the id is not unique.

Please update the redis unique Id.

## Version 2 : Cache

> The first pressure is in read shorten url.

![](./imgs/shortenUrl-V-2.png)

### Cache process

#### Registration

1. Post /shortenUrls api for generate shorten url.
2. Encoding the unique ID by base62 parser. 
3. Saving the map of origin url and shorten url in mongoDB.
4. Saving the map in redis cache.
5. Return the shortenUrl 

#### Redirection

1. Get /shortenUrls/{shortenKey} api.
2. Finding the origin url on redis cache.
3-1. Cache hit. 
3-2. Cache miss. and find the origin url on mongoDB.
4. Redirect 302 to origin url. 

### Point

#### Redis Cache Formate 

```
<string>
Key: api:shortenUrls:{shortenKey}
Value: <string> long url
Expired Time : Default 1 days
```

#### The Order of Save MongoDB and Cache

The mongoDB save (3) must deal with first. 

this is a bad situation example. like below.

1. save redis cache
2. the system break down.
3. save mongoDB

the redis cache will have error data. 

## Version 3 : Prevent DDOS

> When someone use api/shortenUrl/{1...100000} ddos the api. the system will break down.

## Version 4 : Basic Load Balance






 



