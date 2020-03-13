# Intro

6ztr254u8ojF7OH4yRhxCIuum4jDU17aQ9wM6wpeJjmnpJzxUgeifGCuJofU - cms2

1H8i4H6IKiMC0NI96GbKDpx7i4nkp7zFlQrMCrLhiVf1TWROXk8bu9U97rd2 - alice

We are creating 3 users:
    - cms@inveniosoftware.org
    - cms2@inveniosoftware.org
    - alice@inveniosoftware.org

So we have 2 in the CMS collaboration and 1 in ALICE. We are also creating 2 deposits and 1 published record for each.

I will be using cms@inveniosoftware.org as the main user

# Commands


## flags (using me as the example command)

⮀⮀⮀ cap-client -l info me

    {
        "id": 2,
        "email": "cms@inveniosoftware.org"
    }

⮀⮀⮀ cap-client -l error me

    {
        "id": 2,
        "email": "cms@inveniosoftware.org"
    }

⮀⮀⮀ cap-client -l debug me

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /me HTTP/1.1" 200 419
    {
        "id": 2,
        "email": "cms@inveniosoftware.org"
    }
    
⮀⮀⮀ cap-client -v me
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /me HTTP/1.1" 200 419
    {
        "id": 2,
        "email": "cms@inveniosoftware.org"
    }
    
⮀⮀⮀ cap-client -t 6ztr254u8ojF7OH4yRhxCIuum4jDU17aQ9wM6wpeJjmnpJzxUgeifGCuJofU me
(checking with the token of a different user)

    {
        "id": 6,
        "email": "cms2@inveniosoftware.org"
    }
    

⮀⮀⮀ cap-client -v -t 6ztr254u8ojF7OH4yRhxCIuum4jDU17aQ9wM6wpeJjmnpJzxUgeifGCuJofU me
(all together)

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /me HTTP/1.1" 200 420
    {
        "id": 6,
        "email": "cms2@inveniosoftware.org"
    }

## me

⮀⮀⮀ cap-client me

    {
        "id": 2,
        "email": "cms@inveniosoftware.org"
    }


## types

⮀⮀⮀ cap-client types
    
    Available types:
    cms-analysis
    cms-questionnaire


## get-schema

⮀⮀⮀ cap-client get-schema -t wrong-schema
(WRONG SCHEMA)
    
    [ERROR] Choose one of the available analyses types:
    cms-analysis
    cms-questionnaire
    

⮀⮀⮀ cap-client -t 1H8i4H6IKiMC0NI96GbKDpx7i4nkp7zFlQrMCrLhiVf1TWROXk8bu9U97rd2 get-schema -t wrong-schema
(using token for a different user->schema)  
    
    [ERROR] Choose one of the available analyses types:
    alice-analysis
    

⮀⮀⮀ cap-client -v get-schema -t cms-analysis
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /me HTTP/1.1" 200 419
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /schemas/deposits/records/cms-analysis-v0.0.1.json HTTP/1.1" 200 46283
    {
        "$ana_type": {
            "type": "string"
        },
        "$schema": {
            "type": "string"
        },
        ...
        ETC, IT SHOWS THE WHOLE SCHEMA


## get

⮀⮀⮀ cap-client get
    
    [
        {
            "created": "2020-03-12T12:16:33.053695+00:00",
            "metadata": {
                "general_title": "test-cms"
            },
            "pid": "e877655845064d1e8be32a6766c788bc",
            "updated": "2020-03-12T12:16:33.151560+00:00"
        },
        {
            "created": "2020-03-12T12:16:45.560244+00:00",
            "metadata": {
                "general_title": "test-cms-2"
            },
            "pid": "04c966eb3b9e41488d0c1f24136bb1f0",
            "updated": "2020-03-12T12:16:45.639422+00:00"
        }
    ]


⮀⮀⮀ cap-client -t 1H8i4H6IKiMC0NI96GbKDpx7i4nkp7zFlQrMCrLhiVf1TWROXk8bu9U97rd2 get
(different user)    
    
    [
        {
            "created": "2020-03-12T12:22:56.095924+00:00",
            "metadata": {
                "general_title": "test-alice"
            },
            "pid": "0e541fa5167b42ac9b10ea04584251c9",
            "updated": "2020-03-12T12:22:56.197744+00:00"
        },
        {
            "created": "2020-03-12T12:23:03.100813+00:00",
            "metadata": {
                "general_title": "test-alice-2"
            },
            "pid": "ee10a29dcc1b4eb88f50a7105bcbf6a0",
            "updated": "2020-03-12T12:23:03.195216+00:00"
        }
    ]
    
⮀⮀⮀ cap-client -v -t wrong-token get
(WRONG USER TOKEN)
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/?q=&by_me=True HTTP/1.1" 401 259
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/?q=&by_me=True
    Server replied with:
    {
        "status": 401,
        "data": {
            "message": "The server could not verify that you are authorized to access the URL 
                       requested.  You either supplied the wrong credentials (e.g. a bad password), 
                       or your browser doesn't understand how to supply the credentials required.",
            "status": 401
        }
    }
    

⮀⮀⮀ cap-client get --all
(after giving access from cms user 2)

    [
        {
            "created": "2020-03-12T12:16:33.053695+00:00",
            "metadata": {
                "general_title": "test-cms"
            },
            "pid": "e877655845064d1e8be32a6766c788bc",
            "updated": "2020-03-12T12:16:33.151560+00:00"
        },
        {
            "created": "2020-03-12T12:21:32.197485+00:00",
            "metadata": {
                "general_title": "test-cms-user2"
            },
            "pid": "548534315d804b85a3f81331f0fa28c6",
            "updated": "2020-03-12T13:51:52.989543+00:00"
        }
    ]

⮀⮀⮀ cap-client get -p e877655845064d1e8be32a6766c788bc
    
    {
        "created": "2020-03-12T12:16:33.053695+00:00",
        "metadata": {
            "general_title": "test-cms"
        },
        "pid": "e877655845064d1e8be32a6766c788bc",
        "updated": "2020-03-12T12:16:33.151560+00:00"
    }
    
⮀⮀⮀ cap-client -v get -p wrong-pid
(WRONG PID)
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/wrong-pid HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
    
⮀⮀⮀ cap-client -v get -p ee10a29dcc1b4eb88f50a7105bcbf6a0
(no permission)

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/ee10a29dcc1b4eb88f50a7105bcbf6a0 HTTP/1.1" 403 160
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/ee10a29dcc1b4eb88f50a7105bcbf6a0
    Server replied with:
    {
        "status": 403,
        "data": {
            "message": "You don't have the permission to access the requested resource. It is either read-protected or not readable by the server.",
            "status": 403
        }
    }


## get-shared

⮀⮀⮀ cap-client get-shared
    
    [
        {
            "created": "2020-03-12T12:16:57.824804+00:00",
            "metadata": {
                "general_title": "test-cms-pub"
            },
            "pid": "CAP.CMS.I9RN.5D0O",
            "updated": "2020-03-12T12:16:57.824810+00:00"
        }
    ]
    
⮀⮀⮀ cap-client get-shared --all
    
    [
        {
            "created": "2020-03-12T12:16:57.824804+00:00",
            "metadata": {
                "general_title": "test-cms-pub"
            },
            "pid": "CAP.CMS.I9RN.5D0O",
            "updated": "2020-03-12T12:16:57.824810+00:00"
        },
        {
            "created": "2020-03-12T12:22:31.529851+00:00",
            "metadata": {
                "general_title": "test-cms-pub-user2"
            },
            "pid": "CAP.CMS.9ITI.5WNX",
            "updated": "2020-03-12T12:22:31.529858+00:00"
        }
    ]
    
    
⮀⮀⮀ cap-client get-shared -p CAP.CMS.I9RN.5D0O
    
    {
        "created": "2020-03-12T12:16:57.824804+00:00",
        "metadata": {
            "general_title": "test-cms-pub"
        },
        "pid": "CAP.CMS.I9RN.5D0O",
        "updated": "2020-03-12T12:16:57.824810+00:00"
    }


⮀⮀⮀ cap-client -v get-shared -p wrong-pid
(WRONG PID)
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /records/wrong-pid HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/records/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
]


⮀⮀⮀ cap-client get-shared -p CAP.ALICE.DX24.BXDD
    
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/records/CAP.ALICE.DX24.BXDD
    Server replied with:
    {
        "status": 403,
        "data": {
            "message": "You don't have the permission to access the requested resource. It is either read-protected or not readable by the server.",
            "status": 403
        }
    }


## delete

⮀⮀⮀ cap-client -v delete -p wrong-pid

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "DELETE /deposits/wrong-pid HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
    

⮀⮀⮀ cap-client -v delete -p 04c966eb3b9e41488d0c1f24136bb1f0

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "DELETE /deposits/04c966eb3b9e41488d0c1f24136bb1f0 HTTP/1.1" 204 0
    Analysis 04c966eb3b9e41488d0c1f24136bb1f0 deleted.
 
    
⮀⮀⮀ cap-client -v delete -p ee10a29dcc1b4eb88f50a7105bcbf6a0

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "DELETE /deposits/ee10a29dcc1b4eb88f50a7105bcbf6a0 HTTP/1.1" 403 160
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/ee10a29dcc1b4eb88f50a7105bcbf6a0
    Server replied with:
    {
        "status": 403,
        "data": {
            "message": "You don't have the permission to access the requested resource. It is either read-protected or not readable by the server.",
            "status": 403
        }
    }


## publish

⮀⮀⮀ cap-client -v publish -p wrong-id

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "POST /deposits/wrong-id/actions/publish HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-id/actions/publish
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
    
    
⮀⮀⮀ cap-client -v publish -p CAP.CMS.I9RN.5D0O
(maybe could check if already published? probably not necessary)

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "POST /deposits/CAP.CMS.I9RN.5D0O/actions/publish HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/CAP.CMS.I9RN.5D0O/actions/publish
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }


⮀⮀⮀ cap-client -v publish -p ee10a29dcc1b4eb88f50a7105bcbf6a0
(no permission)

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "POST /deposits/ee10a29dcc1b4eb88f50a7105bcbf6a0/actions/publish HTTP/1.1" 403 47
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/ee10a29dcc1b4eb88f50a7105bcbf6a0/actions/publish
    Server replied with:
    {
        "status": 403,
        "data": {
            "message": "Forbidden",
            "status": 403
        }
    }
⮀⮀⮀ cap-client -v publish -p c2fc8391356e40f28132c560dfbf31fe (already published)
```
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


⮀⮀⮀ cap-client -v publish -p 883f0e559a3245199211c78932f42dbf

    {
        "created": "2020-03-12T13:09:13.430094+00:00",
        "metadata": {
            "general_title": "test-pub-2"
        },
        "pid": "883f0e559a3245199211c78932f42dbf",
        "updated": "2020-03-12T13:09:24.483190+00:00"
    }
    
    
## files

⮀⮀⮀ cap-client files list -p e877655845064d1e8be32a6766c788bc

    [
        {
            "id": "616a8d11-6e86-4e89-9266-01b84f9ade48",
            "filename": "dataset.json",
            "filesize": 44624330,
            "checksum": "md5:d32055b012b96998f7f2f6d7d97add3f"
        }
    ]


⮀⮀⮀ cap-client -v files list -p wrong-pid

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/wrong-pid/files HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid/files
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
    
⮀⮀⮀ cap-client files upload -p e877655845064d1e8be32a6766c788bc README.rst
    
    File uploaded successfully.
    
⮀⮀⮀ cap-client files upload -p e877655845064d1e8be32a6766c788bc README.md -o new-readme.md
    
    File uploaded successfully.
    
    
⮀⮀⮀ cap-client -v files upload -p e877655845064d1e8be32a6766c788bc no-file.txt

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 1837
    [ERROR] Unexpected error.
    [DEBUG] [Errno 2] No such file or directory: 'no-file.txt'


⮀⮀⮀ cap-client -v files upload -p wrong-pid no-file.txt

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/wrong-pid HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
    
AFTER ALL THE ABOVE:
⮀⮀⮀ cap-client files list -p e877655845064d1e8be32a6766c788bc
    
    [
        {
            "id": "616a8d11-6e86-4e89-9266-01b84f9ade48",
            "filename": "dataset.json",
            "filesize": 44624330,
            "checksum": "md5:d32055b012b96998f7f2f6d7d97add3f"
        },
        {
            "id": "bf36fcfd-e17c-45c9-9ef4-9e8d145108c7",
            "filename": "new-readme.md",
            "filesize": 587,
            "checksum": "md5:7d9c0e34a4c5b8557d569f9a44b5427f"
        },
        {
            "id": "d66f5c7f-f387-4bd4-82b9-502943bc497e",
            "filename": "README.rst",
            "filesize": 1285,
            "checksum": "md5:0371d8274a780b4e741cb9a4c2afaf71"
        }
    ]
    
    
⮀⮀⮀ cap-client files remove -p e877655845064d1e8be32a6766c788bc dataset.json
    
    File dataset.json removed.
    

⮀⮀⮀ cap-client files remove -p wrong-pid dataset.json

    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }


⮀⮀⮀ cap-client files remove -p e877655845064d1e8be32a6766c788bc
    
    Usage: cap-client files remove [OPTIONS] FILENAME
    Try "cap-client files remove --help" for help.
    
    Error: Missing argument "FILENAME".
    

⮀⮀⮀ cap-client files download -p e877655845064d1e8be32a6766c788bc README.rst
    
    File saved as README.rst
    
    
⮀⮀⮀ cap-client files download -p wrong-pid README.rst

    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
    
⮀⮀⮀ cap-client files download -p e877655845064d1e8be32a6766c788bc -o new_read.rst README.rst
    
    File saved as new_read.rst
    

⮀⮀⮀ cap-client -v files download -p e877655845064d1e8be32a6766c788bc no-file.txt
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 1833
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /files/502b84b5-5901-4c1c-97d9-9b12153909ab/no-file.txt HTTP/1.1" 404 61
    Traceback (most recent call last):
      File "/Users/iliaskoutsakis/projects/cap-client/cap_client/cli/files_cli.py", line 105, in download
        ctx.obj.cap_api.download_file(pid, filename, output_file)
      File "/Users/iliaskoutsakis/projects/cap-client/cap_client/cap_api.py", line 371, in download_file
        stream=True
      File "/Users/iliaskoutsakis/projects/cap-client/cap_client/cap_api.py", line 95, in _make_request
        data=response_data)
    cap_client.errors.BadStatusCode: <exception str() failed>
    
    During handling of the above exception, another exception occurred:
    
    Traceback (most recent call last):
      File "/Users/iliaskoutsakis/.virtualenvs/python36/bin/cap-client", line 11, in <module>
        load_entry_point('cap-client', 'console_scripts', 'cap-client')()
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/click/core.py", line 764, in __call__
        return self.main(*args, **kwargs)
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/click/core.py", line 717, in main
        rv = self.invoke(ctx)
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/click/core.py", line 1137, in invoke
        return _process_result(sub_ctx.command.invoke(sub_ctx))
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/click/core.py", line 1137, in invoke
        return _process_result(sub_ctx.command.invoke(sub_ctx))
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/click/core.py", line 956, in invoke
        return ctx.invoke(self.callback, **ctx.params)
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/click/core.py", line 555, in invoke
        return callback(*args, **kwargs)
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/click/decorators.py", line 17, in new_func
        return f(get_current_context(), *args, **kwargs)
      File "/Users/iliaskoutsakis/projects/cap-client/cap_client/cli/files_cli.py", line 109, in download
        logging.error(str(e))
      File "/Users/iliaskoutsakis/projects/cap-client/cap_client/errors.py", line 55, in __str__
        }, indent=4))
      File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/json/__init__.py", line 238, in dumps
        **kw).encode(obj)
      File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/json/encoder.py", line 201, in encode
        chunks = list(chunks)
      File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/json/encoder.py", line 430, in _iterencode
        yield from _iterencode_dict(o, _current_indent_level)
      File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/json/encoder.py", line 404, in _iterencode_dict
        yield from chunks
      File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/json/encoder.py", line 437, in _iterencode
        o = _default(o)
      File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/json/encoder.py", line 180, in default
        o.__class__.__name__)
    TypeError: Object of type 'Response' is not JSON serializable
    
    
# REPOSITORIES

⮀⮀⮀ cap-client repositories upload -p e877655845064d1e8be32a6766c788bc -u https://github.com/Lilykos/hepcrawl
    
    Repository https://github.com/Lilykos/hepcrawl saved in analysis e877655845064d1e8be32a6766c788bc.
    {
        "webhooks": []
    }


⮀⮀⮀ cap-client repositories upload -p e877655845064d1e8be32a6766c788bc -u https://github.com/Lilykos/hepcrawl -w push
    
    Repository https://github.com/Lilykos/hepcrawl saved in analysis e877655845064d1e8be32a6766c788bc.
    {
        "webhooks": [
            {
                "branch": "master",
                "event_type": "push",
                "host": "github.com",
                "name": "hepcrawl",
                "owner": "Lilykos",
                "snapshots": []
            }
        ]
    }


⮀⮀⮀ cap-client repositories upload -p e877655845064d1e8be32a6766c788bc -u https://github.com/Lilykos/hepcrawl -w release
    
    Repository https://github.com/Lilykos/hepcrawl saved in analysis e877655845064d1e8be32a6766c788bc.
    {
        "webhooks": [
            {
                "branch": "master",
                "event_type": "push",
                "host": "github.com",
                "name": "hepcrawl",
                "owner": "Lilykos",
                "snapshots": []
            },
            {
                "branch": null,
                "event_type": "release",
                "host": "github.com",
                "name": "hepcrawl",
                "owner": "Lilykos",
                "snapshots": []
            }
        ]
    }
    
⮀⮀⮀ cap-client repositories upload -p wrong-pid -u https://github.com/Lilykos/hepcrawl
    
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid/actions/upload
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }


⮀⮀⮀ cap-client -v repositories upload -p e877655845064d1e8be32a6766c788bc -u https://githoooob.com/Lilykos/hepcrawl
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "POST /deposits/e877655845064d1e8be32a6766c788bc/actions/upload HTTP/1.1" 400 46
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/e877655845064d1e8be32a6766c788bc/actions/upload
    Server replied with:
    {
        "status": 400,
        "data": {
            "status": 400,
            "message": "Invalid git URL."
        }
    }
    
⮀⮀⮀ cap-client -v repositories upload -p 0e541fa5167b42ac9b10ea04584251c9 -u https://githoooob.com/Lilykos/hepcrawl
(NO ACCESS TO PID)

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "POST /deposits/0e541fa5167b42ac9b10ea04584251c9/actions/upload HTTP/1.1" 403 47
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/0e541fa5167b42ac9b10ea04584251c9/actions/upload
    Server replied with:
    {
        "status": 403,
        "data": {
            "message": "Forbidden",
            "status": 403
        }
    }
    
    
## clone

⮀⮀⮀ cap-client -v clone -p e877655845064d1e8be32a6766c788bc

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "POST /deposits/e877655845064d1e8be32a6766c788bc/actions/clone HTTP/1.1" 500 291
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/e877655845064d1e8be32a6766c788bc/actions/clone
    Server replied with:
    {
        "status": 500,
        "data": null
    }
    
(AND THE CAP RESPONSE)

    127.0.0.1 - - [12/Mar/2020 14:29:40] "POST /deposits/e877655845064d1e8be32a6766c788bc/actions/clone HTTP/1.1" 500 -
    Error on request:
    Traceback (most recent call last):
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/werkzeug/serving.py", line 270, in run_wsgi
        execute(self.server.app)
    ...
    ...
    ...
      File "/Users/iliaskoutsakis/.virtualenvs/python36/src/invenio-deposit/invenio_deposit/views/rest.py", line 220, in post
        record = getattr(record, action)(pid=pid)
      File "/Users/iliaskoutsakis/.virtualenvs/python36/src/invenio-deposit/invenio_deposit/api.py", line 72, in wrapper
        result = method(self_or_cls, *args, **kwargs)
      File "/Users/iliaskoutsakis/cap/cap/modules/deposit/api.py", line 289, in clone
        del data['_deposit'], data['control_number']
    KeyError: 'control_number'

⮀⮀⮀ cap-client clone -p CAP.CMS.4M30.NVMX
    
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/CAP.CMS.4M30.NVMX/actions/clone
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }


## permissions

⮀⮀⮀ cap-client -v permissions add -p e877655845064d1e8be32a6766c788bc -u cms2@inveniosoftware.org -r read
OR
⮀⮀⮀ cap-client -v permissions remove -p e877655845064d1e8be32a6766c788bc -u cms2@inveniosoftware.org -r read
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "POST /deposits/e877655845064d1e8be32a6766c788bc/actions/permissions HTTP/1.1" 500 291
    [ERROR] Unexpected error.
    [DEBUG] Something went wrong when trying to connect to http://localhost:5000/deposits/e877655845064d1e8be32a6766c788bc/actions/permissions
    Server replied with:
    {
        "status": 500,
        "data": null
    }
    
(AND THE CAP RESPONSE)

    127.0.0.1 - - [12/Mar/2020 14:43:11] "POST /deposits/e877655845064d1e8be32a6766c788bc/actions/permissions HTTP/1.1" 500 -
    Error on request:
    Traceback (most recent call last):
      File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/werkzeug/serving.py", line 270, in run_wsgi
        execute(self.server.app)
      ...
      ...
      ... 
      File "/Users/iliaskoutsakis/cap/cap/modules/deposit/api.py", line 200, in permissions
        return self.edit_permissions(data)
      File "/Users/iliaskoutsakis/cap/cap/modules/deposit/api.py", line 358, in edit_permissions
        if obj['type'] == 'user':
    TypeError: string indices must be integers
    
⮀⮀⮀ cap-client -v permissions get -p e877655845064d1e8be32a6766c788bc

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 212
    {
        "permissions": {
            "deposit-admin": {
                "roles": [],
                "users": [
                    "cms@inveniosoftware.org"
                ]
            },
            "deposit-read": {
                "roles": [],
                "users": [
                    "cms@inveniosoftware.org"
                ]
            },
            "deposit-update": {
                "roles": [],
                "users": [
                    "cms@inveniosoftware.org"
                ]
            }
        }
    }


## metadata

### simple fields (set/get/remove)

⮀⮀⮀ cap-client metadata set -p e877655845064d1e8be32a6766c788bc array_field val1
    
    {
        "array_field": "val1",
        "general_title": "test-cms"
    }
    
⮀⮀⮀ cap-client metadata get -p e877655845064d1e8be32a6766c788bc array_field
    
    "val1"

⮀⮀⮀ cap-client metadata remove -p e877655845064d1e8be32a6766c788bc array_field
    
    {
        "general_title": "test-cms"
    }

⮀⮀⮀ cap-client -v metadata set -p wrong-pid array_field val1

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/wrong-pid HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }
    

⮀⮀⮀ cap-client -v metadata remove -p wrong-pid array_field

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/wrong-pid HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }

### arrays    
⮀⮀⮀ cap-client metadata append -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes AN-1234/111
    
    {
        "basic_info": {
            "ana_notes": [
                "AN-1234/123",
                "AN-1234/122",
                "AN-1234/111"
            ]
        },
        "general_title": "test-cms"
    }

⮀⮀⮀ cap-client metadata append -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes val1
(validation works)
    
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/e877655845064d1e8be32a6766c788bc
    Server replied with:
    {
        "status": 400,
        "data": {
            "status": 400,
            "message": "Validation error. Try again with valid data",
            "errors": [
                {
                    "field": [
                        "basic_info",
                        "ana_notes",
                        3
                    ],
                    "message": "'val1' does not match '^AN-[0-9]{4}/[0-9]{3}$'"
                }
            ]
        }
    }
   

⮀⮀⮀ cap-client -v metadata get -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes.1
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 291
    [ERROR] Unexpected error.
    [DEBUG] list indices must be integers or slices, not str


⮀⮀⮀ cap-client -v metadata get -p wrong-pid basic_info.ana_notes.0

    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/wrong-pid HTTP/1.1" 404 49
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/wrong-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }

### nested

⮀⮀⮀ cap-client metadata get -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes
    
    [
        "AN-1234/123",
        "AN-1234/122",
        "AN-1234/111"
    ]
    
    
⮀⮀⮀ cap-client -v metadata set -p e877655845064d1e8be32a6766c788bc basic_info.abstract "test abstract"

    {
        "basic_info": {
            "abstract": "test abstract",
            "ana_notes": [
                "AN-1234/123",
                "AN-1234/122",
                "AN-1234/111"
            ]
        },
        "general_title": "test-cms"
    }


⮀⮀⮀ cap-client -v metadata remove -p e877655845064d1e8be32a6766c788bc basic_info.abstract
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 263
    {
        "basic_info": {
            "ana_notes": [
                "AN-1234/123",
                "AN-1234/122",
                "AN-1234/111"
            ]
        },
        "general_title": "test-cms"
    }

⮀⮀⮀ cap-client -v metadata remove -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes.0

    {
        "array_field": "a.v",
        "basic_info": {
            "ana_notes": [
                "AN-1234/122",
                "AN-1234/111"
            ]
        },
        "general_title": "test-cms"
    }

### what is this

we start with 2 items
⮀⮀⮀ cap-client -v metadata get -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "GET /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 249
    [
        "AN-1111/001",
        "AN-1111/002"
    ]

when we SET on 0 position, it appends on the front    
⮀⮀⮀ cap-client -v metadata set -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes.0 AN-1111/003
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 263
    {
        "array_field": "a.v",
        "basic_info": {
            "ana_notes": [
                "AN-1111/003",
                "AN-1111/001",
                "AN-1111/002"
            ]
        },
        "general_title": "test-cms"
    }


when we SET on NON-EXISTING position, error (makes sense)
⮀⮀⮀ cap-client -v metadata set -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes.5 AN-1111/004
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 400 51
    [ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/e877655845064d1e8be32a6766c788bc
    Server replied with:
    {
        "status": 400,
        "data": {
            "status": 400,
            "message": "Could not patch JSON."
        }
    }

when we SET it at the END of the array, it replaces the existing item, which then gets placed after the new one
⮀⮀⮀ cap-client -v metadata set -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes.2 AN-1111/004
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 277
    {
        "array_field": "a.v",
        "basic_info": {
            "ana_notes": [
                "AN-1111/003",
                "AN-1111/001",
                "AN-1111/004",
                "AN-1111/002"
            ]
        },
        "general_title": "test-cms"
    }
    
    
append works as expected
⮀⮀⮀ cap-client -v metadata append -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes AN-1111/005
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 291
    {
        "array_field": "a.v",
        "basic_info": {
            "ana_notes": [
                "AN-1111/003",
                "AN-1111/001",
                "AN-1111/004",
                "AN-1111/002",
                "AN-1111/005"
            ]
        },
        "general_title": "test-cms"
    }
 
 remove also   
 ⮀⮀⮀ cap-client -v metadata remove -p e877655845064d1e8be32a6766c788bc basic_info.ana_notes.0
    
    [DEBUG] Starting new HTTP connection (1): localhost
    [DEBUG] http://localhost:5000 "PATCH /deposits/e877655845064d1e8be32a6766c788bc HTTP/1.1" 200 277
    {
        "array_field": "a.v",
        "basic_info": {
            "ana_notes": [
                "AN-1111/001",
                "AN-1111/004",
                "AN-1111/002",
                "AN-1111/005"
            ]
        },
        "general_title": "test-cms"
    }

⮀⮀⮀ cap-client -v create --json-file cms.json -t cms-analysis --version 0.0.1

```
[DEBUG] Starting new HTTP connection (1): localhost
[DEBUG] http://localhost:5000 "GET /me HTTP/1.1" 200 740
[DEBUG] Starting new HTTP connection (1): localhost
[DEBUG] http://localhost:5000 "POST /deposits/ HTTP/1.1" 201 19749
[DEBUG] Starting new HTTP connection (1): localhost
[DEBUG] http://localhost:5000 "PUT /deposits/ HTTP/1.1" 405 86
[ERROR] Something went wrong when trying to connect to http://localhost:5000/deposits/
Server replied with:
{
    "status": 405,
    "data": {
        "message": "The method is not allowed for the requested URL.",
        "status": 405
    }
}
```


```
Traceback (most recent call last):
  File "/Users/iliaskoutsakis/.virtualenvs/python36/src/invenio-deposit/invenio_deposit/api.py", line 77, in wrapper
    self_or_cls.indexer.index(result)
  File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/invenio_indexer/api.py", line 125, in index
    body=self._prepare_record(record, index, doc_type),
  File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/elasticsearch/client/utils.py", line 73, in _wrapped
    return func(*args, params=params, **kwargs)
  File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/elasticsearch/client/__init__.py", line 300, in index
    _make_path(index, doc_type, id), params=params, body=body)
  File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/elasticsearch/transport.py", line 312, in perform_request
    status, headers, data = connection.perform_request(method, url, params, body, ignore=ignore, timeout=timeout)
  File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/elasticsearch/connection/http_requests.py", line 90, in perform_request
    self._raise_error(response.status_code, raw_data)
  File "/Users/iliaskoutsakis/.virtualenvs/python36/lib/python3.6/site-packages/elasticsearch/connection/base.py", line 125, in _raise_error
    raise HTTP_EXCEPTIONS.get(status_code, TransportError)(status_code, error_message, additional_info)
elasticsearch.exceptions.RequestError: TransportError(400, 'illegal_argument_exception', 'Limit of total fields [1000] in index [deposits-records-cms-analysis-v0.0.1] has been exceeded')
```