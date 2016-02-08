## Route Sample

### Parameters

column name|detail
:--:|:--:|
:id|Ignore column for AI, Return NULL
:github_id|GitHub repository ID
                                  :name| Repository name
                                  :language| Programing language
                                  :stargazers_count| star count
                                  :forks_count|fork count
                                  :commit_created_at| repository create date
                                  :commit_updated_at|repository update date
                                  :owner_id|GitHub user ID
                                  :owner_followers|user follower count
                                  :owner_following|user following count
                                  :owner_created_at|user create date
                                  :owner_updated_at|user update date
---
### All repositories
#### Route
`GET /github`
#### Request Sample
`http://localhost:9393/github?order_by=forks_count&desc_flg=1&limit=1`
#### Response Sample
```.json
[

    {
        "id": null,
        "github_id": ​943149,
        "name": null,
        "language": "javascript",
        "stargazers_count": ​46084,
        "forks_count": ​12328,
        "commit_created_at": "2010-09-27T17:22:42.000Z",
        "commit_updated_at": "2016-02-03T16:12:16.000Z",
        "owner_id": ​230541,
        "owner_followers": ​11301,
        "owner_following": ​13,
        "owner_created_at": "2010-03-25T22:02:56.000Z",
        "owner_updated_at": "2016-01-12T10:00:27.000Z"
    }

]
```
---
### By language
#### Route
`/github/language/:language`
#### Request Sample
`/github/language/ruby?order_by=stargazers_count&limit=1`
#### Response Sample
```.json
[

    {
        "id": null,
        "github_id": ​562972,
        "name": null,
        "language": "ruby",
        "stargazers_count": ​500,
        "forks_count": ​58,
        "commit_created_at": "2010-03-15T08:14:24.000Z",
        "commit_updated_at": "2016-01-24T04:52:52.000Z",
        "owner_id": ​2991,
        "owner_followers": ​61,
        "owner_following": ​8,
        "owner_created_at": "2008-03-13T15:42:47.000Z",
        "owner_updated_at": "2015-10-30T15:27:34.000Z"
    }

]
```
---
### GitHub id
#### Route
`/github/:id`
#### Request Sample
`/github/id/13584262`
#### Response Sample
```.json
{

    "id": null,
    "github_id": ​13584262,
    "name": null,
    "language": "javascript",
    "stargazers_count": ​8944,
    "forks_count": ​637,
    "commit_created_at": "2013-10-15T08:16:40.000Z",
    "commit_updated_at": "2016-02-03T15:04:00.000Z",
    "owner_id": ​121766,
    "owner_followers": ​3549,
    "owner_following": ​173,
    "owner_created_at": "2009-09-01T06:06:14.000Z",
    "owner_updated_at": "2016-02-01T21:12:52.000Z"

}
```