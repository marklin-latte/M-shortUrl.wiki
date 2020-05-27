
## Definition Requirement

* Registering a origin url and return a shorten url.
* The length of the shortened path should start from 2 letters and be unique

## Version 1 : Basic

> The version 1 is a basic system. it just can work for requirement. 

![](./imgs/shortenUrl-V-1.png)

### Process

#### Registration

* (1) Post /shortenUrls api.
* (2) Encoding the unique ID by base62 parser.
* (3) Saving the map of origin url and shorten url in mongoDB.
* (4) Return the shortenUrl

#### Redirection

* (1) Get /shortenUrls/{shortenKey} api.
* (2) Finding the origin url on mongoDB.
* (3) Redirect 302 to origin url.

### Point

#### Point 1. LongUrl to ShortenUrl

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

#### Point 2. MongoDB Schema

```
{
  baseId: <Integer>
  originUrlUrl: <String>
  shortenKey: <String> (Unique Indexes)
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

#### Point 3. Web API Recommand Non-Blocking Framework. 

Because the most work is i/o task.

Non-Blocking Framework or Language : NeverBlock、Revactor、NodeJs、Golang

#### Point 4. The Unique ID

There are two method that generate the unique ID.

* MongoDB : get the last ID.
* Redis : maintain distribute global ID.

I recommand to use Redis. because the performance better than mongoDB.

**Important !! Don't forget that redis have probability of loss data**

So if insert shorten key in mongoDB, and the id is not unique. Please update the redis unique Id with the last unique Id in mongoDB.

## Version 2 : Cache

> The first pressure is in read shorten url.

![](./imgs/shortenUrl-V-2.png)

### Cache process

#### Registration

* (1) Post /shortenUrls api for generate shorten url.
* (2) Encoding the unique ID by base62 parser. 
* (3) Saving the map of origin url and shorten url in mongoDB.
* (4) Saving the map in redis cache.
* (5) Return the shortenUrl 

#### Redirection

* (1) Get /shortenUrls/{shortenKey} api.
* (2) Finding the origin url on redis cache.
* (3-1) Cache hit. 
* (3-2) Cache miss. and find the origin url on mongoDB.
* (4) Redirect 302 to origin url. 

### Point

#### Point 1. Redis Cache Formate 

```
<string>
Key: api:shortenUrls:{shortenKey}
Value: <string> long url
Expired Time : Default 1 days
```

#### Point 2. The Order of MongoDB and Cache Operation.

The mongoDB operation must deal with first. 

See below. This is a error situation example. 

1. save redis cache
2. save mongoDB ( break down ! )

the redis cache will have error data. 

## Version 3 : Prevent Cache Miss DDOS

> When someone use api/shortenUrl/{1...100000} ddos the api. the system will break down.

![](./imgs/shortenUrl-V-3.png)

### Process

#### Registration

* (1) Post /shortenUrls api for generate shorten url.
* (2) Encoding the unique ID by base62 parser. 
* (3) Saving the map of origin url and shorten url in mongoDB.
* (4) Saving the map in redis cache.
* (5) Adding the shorten key in bloom filter (redis)
* (6) Return the shortenUrl 

#### Redirection

* (1) Get /shortenUrls/{shortenKey} api.
* (2) Checking the shorten key that exist in Bloom Filter.
* (3-1) Not exist. goto step 4. 
* (3-2) Exist. execute the cache step. 
* (4) Redirect 302 or 404 to origin url. 

### Point

#### Point 1. Bloom Filter

Bloom Filter is a data structure. it can check whether or not a key exist in bloom filter.

**What is different between bloom filter and hashtable ?**

If I have data 100 MB, and I put all data in hashtable. and the size at least 100 MB.

If I put all data in bloom filter. and the size at least 5 MB. it mean that I only need 5% space for checking a key that exist.

**But Bloom filter has false positive rate of 1%~2%**

If a key exist in bloom filter, it have 2% misjudgment that the key not exist in bloom filter.

## Version 4 : Basic Distribute System

> The single marchine has limit. it is a basic distribute system for shorten url system.

![](./imgs/shortenUrl-V-4.png)


### Point

#### Point 1. Web API Load balance

It is basic web api load balance system. and don't forget the high availability of load balance service.

#### Point 2. MongoDB Sharding

The mongodb schema like below.

```
{
  baseId: <Integer>
  originUrlUrl: <String>
  shortenKey: <String> (Unique Indexes)
  createdAt: <Integer>
  deletedAt: <Integer>
}
```

We select the field of `shortenKey` as sharding key. Because it can disperse flow equally for every shard. 






 



