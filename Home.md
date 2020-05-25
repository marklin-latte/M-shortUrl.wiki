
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






 



