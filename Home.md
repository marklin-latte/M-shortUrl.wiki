
## Definition Requirement

## Version 1 : Basic

> The version 1 is a basic system. it just can work for requirement. 

### The Version 1 Point

#### 1. LongUrl to ShortenUrl

#### 2. Why use Mongodb ? Why don't use MySQL or RDBMS ?

> the system will have a big single table.

Mongodb is scalable than mysql. 

Why ? Mysql have partition and shard table. Why don't use it ?

Mysql partition is shard to multi table on a machine. the machine disk is risk.

Mysql shard table 

### 3. Web API must select Non-Blocking Framework. Like NeverBlock、Revactor、NodeJs、Golang

Because the most work is i/o task.

## Version 2 : Cache

> The first pressure is in read shorten url.

### Cache process

#### User register a long url.

1. Creating a mapping in mongodb.
2. Creating a cache in redis. and set an expire time for save cache space.

```
<string>
Key: api:shortenUrls:{shortenKey}
Value: <string> long url
Expired Time : Default 1 days
```
#### User use a shorten url.

1. Checking cache.
2-1. if cache hit. Returning the result. reset the expire time of cache.
2-2. if cache miss. find the mongodb and set the cache and expire time.
3. redirect 302 long url.

## Version 3 : Prevent DDOS

> When someone use api/shortenUrl/{1...100000} ddos the api. the system will break down.

## Version 4 : Basic Load Balance






 



