
## Definition Requirement

## Version 1 : Basic

> The version 1 is a basic system. it just can work for requirement. 

### The Version 1 Point

#### 1. LongUrl to ShortenUrl

The shorten strings are generated from 62 characters ([a-z,A-Z,0-9]). With 62 chars we can shorten :

```
62^1 = 62 url
62^2 = 3844 url
...
62^6 = ~5 billion
```
and I think at 62^6 is enough for most shorten system. if not enough, you can get 62^7 or 62^8.

and then we will generate a unique id using base 62. like below example : 

```
CHARS62 = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
1 => base62 convert => a
2 => base62 convert => b
62 => base62 convert => 9
..
63 => base 62 convert => aa
```

**But it is a predictable strings. So I shuffled the CHARS62**

```
SHUFFLED_CHARS62 = "IkKBsnXz3RVhqcC2E6mwLbGPaTpWeZMvO4iu09SF5QtUjdNoxf7Y1DlHgAyJ8r";

1 => base62 convert => I
2 => base62 convert => k
62 => base62 convert => K
..
63 => base 62 convert => II
```



#### 2. MongoDB Schema

```
{
  baseId: <Integer>
  originUrlUrl: <String>
  shortenKey: <String>
  createdAt: <Integer>
  deletedAt: <Integer>
}
```

**Why use MongoDB ?**

> the system will have a big single table.

Mongodb is scalable than mysql. 

Why ? Mysql have partition and shard table. Why don't use it ? Mysql partition is shard to multi table on a machine. the machine disk is risk. and share table will change the application operation. it mean when you write a 
select sql. it is like below : 

```
SELECT * FROM TABLE-1
or
SELECT * FROM TABLE-2
```

You must assign the table.

#### 3. Web API must select Non-Blocking Framework. Like NeverBlock、Revactor、NodeJs、Golang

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






 



