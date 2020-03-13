### Type errors
```
[ERROR] Choose one of the available analyses types:
cms-analysis
cms-questionnaire
```
to
```
{
    "status": 503,
    "message": "The analysis name is not available to you or does not exist. Please select one of the valid analysis types.",
    "available_analysis_types": [
        "cms-analysis",
        "cms-questionaire"
    ]
}
```

### 404 pid

```
[ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
Server replied with:
{
    "status": 404,
    "data": {
        "status": 404,
        "message": "PID does not exist."
    }
}
```

to

```
{
    "status": 404,
    "message": "PID does not exist."
}
```

### 403 no permission

```
{
    "status": 403,
    "data": {
        "message": "You don't have the permission to access the requested resource. It is either read-protected or not readable by the server.",
        "status": 403
    }
}
```

to

```
{
    "status": 403,
    "message": "You don't have the permission to access the requested resource. It is either read-protected or not readable by the server."
}
```

### file not found

```
[DEBUG] Starting new HTTP connection (1): localhost
[DEBUG] http://localhost:5000 "GET /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 1837
[ERROR] Unexpected error.
[DEBUG] [Errno 2] No such file or directory: 'no-file.txt'
```

to

```
{
    "status": 404,
    "No such file or directory: 'no-file.txt'"
}
```

### git
```
[ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/e877655845064d1e8be32a6766c788bc/actions/upload
Server replied with:
{
    "status": 400,
    "data": {
        "status": 400,
        "message": "Invalid git URL."
    }
}
```

to

```
{
    "status": 400,
    "message": "Invalid git URL. Please provide a valid GitHub/CERN GitLab URL."
}
```

### publish already published record (could be nice, maybe?)

```
⮀⮀⮀ cap-client -v publish -p c2fc8391356e40f28132c560dfbf31fe
[DEBUG] Starting new HTTP connection (1): localhost
[DEBUG] http://localhost:5000 "POST /deposits/c2fc8391356e40f28132c560dfbf31fe/actions/publish HTTP/1.1" 403 52
[ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/c2fc8391356e40f28132c560dfbf31fe/actions/publish
Server replied with:
{
    "status": 403,
    "data": {
        "message": "Invalid action",
        "status": 403
    }
}
```

to

```
{
    "status": 403,
    "message": "The record has already been published, with id CAP.CMS.4M30.NVMX."
}
```


