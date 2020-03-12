# ME
$ cap-client me
    
    {
        "id": 1,
        "email": "info@inveniosoftware.org"
    }

# PUBLISH
$ cap-client publish -p e8e503ba13204029a86de9d94365aeca

    {
        "created": "2020-03-11T16:05:57.858662+00:00",
        "metadata": {
            "general_title": "test2"
        },
        "pid": "e8e503ba13204029a86de9d94365aeca",
        "updated": "2020-03-11T17:03:17.083375+00:00"
    }

# DELETE

$ cap-client delete -p f6eb71b1b0b949448f9e2c6ad18c417e
    
    Analysis f6eb71b1b0b949448f9e2c6ad18c417e deleted.


# GET
$ cap-client get -p 06b80c0a3d234de4ad13f4b31b14ffd4
    
    {
        "created": "2020-03-11T13:25:12.402369+00:00",
        "metadata": {
            "general_title": "test"
        },
        "pid": "06b80c0a3d234de4ad13f4b31b14ffd4",
        "updated": "2020-03-11T13:25:12.534259+00:00"
    }

$ cap-client get --all
    
    [
        {
            "created": "2020-03-11T13:25:12.402369+00:00",
            "metadata": {
                "general_title": "test"
            },
            "pid": "06b80c0a3d234de4ad13f4b31b14ffd4",
            "updated": "2020-03-11T13:25:12.534259+00:00"
        },
        {
            "created": "2020-03-11T16:05:57.858662+00:00",
            "metadata": {
                "general_title": "test2"
            },
            "pid": "e8e503ba13204029a86de9d94365aeca",
            "updated": "2020-03-11T16:05:57.945873+00:00"
        }
    ]

# GET-SHARED
$ cap-client get-shared (--all)
    
    [
        {
            "created": "2020-03-11T14:58:12.840157+00:00",
            "metadata": {
                "general_title": "lolo"
            },
            "pid": "CAP.CMS.4U2W.ITL8",
            "updated": "2020-03-11T14:58:12.840163+00:00"
        },
        {
            "created": "2020-03-11T15:21:42.196806+00:00",
            "metadata": {
                "general_title": "test-pub2"
            },
            "pid": "CAP.CMS.5ZVY.KEZ0",
            "updated": "2020-03-11T15:21:42.196811+00:00"
        }
    ]

$ cap-client get-shared -p CAP.CMS.5ZVY.KEZ0
    
    {
        "created": "2020-03-11T15:21:42.196806+00:00",
        "metadata": {
            "general_title": "test-pub2"
        },
        "pid": "CAP.CMS.5ZVY.KEZ0",
        "updated": "2020-03-11T15:21:42.196811+00:00"
    }

# METADATA

$ cap-client metadata set myfield helloworld -p 06b80c0a3d234de4ad13f4b31b14ffd4
    
    {
        "general_title": "test",
        "myfield": "helloworld"
    }

$ cap-client metadata get myfield -p 06b80c0a3d234de4ad13f4b31b14ffd4
    
    "helloworld"

$ cap-client metadata remove myfield -p 06b80c0a3d234de4ad13f4b31b14ffd4

    {
        "general_title": "test"
    }
    
$ cap-client metadata set my_new_field my_new_value -p 06b80c0a3d234de4ad13f4b31b14ffd4 -f ~/cap/INSTALL.rst
   
    {
        "general_title": "test",
        "my_new_field": "my_new_value"
    }
AND THEN
$ cap-client files list -p 06b80c0a3d234de4ad13f4b31b14ffd4

    [
        {
            "id": "be6e28c6-324f-40c9-b625-3f6c11cf2f01",
            "filename": "INSTALL.rst",
            "filesize": 12123,
            "checksum": "md5:a724743c0557cf1f3848a09299ed5d86"
        },
        {
            "id": "4c6fef99-0701-4365-ad43-d8cb81c339ba",
            "filename": "README.rst",
            "filesize": 1285,
            "checksum": "md5:0371d8274a780b4e741cb9a4c2afaf71"
        }
    ]


# PERMISSIONS
$ cap-client permissions get -p 06b80c0a3d234de4ad13f4b31b14ffd4
    
    {
        "permissions": {
            "deposit-admin": {
                "roles": [],
                "users": [
                    "info@inveniosoftware.org"
                ]
            },
            "deposit-read": {
                "roles": [],
                "users": [
                    "info@inveniosoftware.org"
                ]
            },
            "deposit-update": {
                "roles": [],
                "users": [
                    "info@inveniosoftware.org"
                ]
            }
        }
    }
    
# FILES
$ cap-client files list -p 06b80c0a3d234de4ad13f4b31b14ffd4

    [
        {
            "id": "ae45b835-3c4f-4263-9576-1d91834c7c16",
            "filename": "repositories/github.com/Lilykos/test-repo/master.tar.gz",
            "filesize": 279,
            "checksum": "md5:a1ae3d83ee278eb8319b70ee73158918"
        },
        {
            "id": "715917b7-a313-4add-b929-249f3ec564df",
            "filename": "repositories/github.com/Lilykos/test-repo.tar.gz",
            "filesize": 279,
            "checksum": "md5:a1ae3d83ee278eb8319b70ee73158918"
        },
        {
            "id": "9b6b91b4-dce0-4cec-8f7c-14389b69b96f",
            "filename": "repositories/github.com/Lilykos/hepcrawl.tar.gz",
            "filesize": 28099,
            "checksum": "md5:6271be1304be3d23841736c64595e895"
        }
    ]
    
$ cap-client files remove -p 06b80c0a3d234de4ad13f4b31b14ffd4 repositories/github.com/Lilykos/hepcrawl.tar.gz
    
    File repositories/github.com/Lilykos/hepcrawl.tar.gz removed.
    TODO bad error message 
    
$ cap-client files upload -p 06b80c0a3d234de4ad13f4b31b14ffd4 README.rst
    
    File uploaded successfully.
    
$ cap-client files download -p 06b80c0a3d234de4ad13f4b31b14ffd4 -o lol.txt README.rst
    
    File saved as lol.txt


    
# REPOSITORIES
$ cap-client repositories upload -p 06b80c0a3d234de4ad13f4b31b14ffd4 -u https://github.com/Lilykos/hepcrawl -w release
    
    Repository https://github.com/Lilykos/hepcrawl saved in analysis 06b80c0a3d234de4ad13f4b31b14ffd4.
    {
        "webhooks": [
            {
                "branch": null,
                "event_type": "release",
                "host": "github.com",
                "name": "test-repo",
                "owner": "Lilykos",
                "snapshots": [
                    {
                        "created": "2020-03-11T13:45:16.199496+00:00",
                        "payload": {
                            "author": {
                                "id": 2445433,
                                "name": "Lilykos"
                            },
                            "branch": null,
                            "commit": null,
                            "event_type": "release",
                            "link": "https://github.com/Lilykos/test-repo/releases/tag/0.2",
                            "release": {
                                "name": "test",
                                "tag": "0.2"
                            }
                        }
                    }
                ]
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
    
# TYPES
$ cap-client types
    
    Available types:
    alice-analysis
    atlas-analysis
    cms-analysis
    cms-questionnaire
    lhcb
    
# GET-SCHEMA
$ cap-client get-schema -t cms

    [ERROR] Choose one of the available analyses types:
    alice-analysis
    atlas-analysis
    cms-analysis
    cms-questionnaire
    lhcb
    
$ cap-client get-schema -t cms-analysis

    {
        "$ana_type": {
            "type": "string"
        },
        "$schema": {
            "type": "string"
        }, 
        
        ETC IT WORKS FINE

# GENERAL ERRORS
$ cap-client metadata remove myfield -p some-pid
    
    [ERROR] Something went wrong when trying to connect to http://localhost:3000/api/deposits/some-pid
    Server replied with:
    {
        "status": 404,
        "data": {
            "status": 404,
            "message": "PID does not exist."
        }
    }

$ cap-client metadata remove myfield -p 06b80c0a3d234de4ad13f4b31b14ffd4
    
    [ERROR] Something went wrong when trying to connect to http://localhost:3000/api/deposits/06b80c0a3d234de4ad13f4b31b14ffd4
    Server replied with:
    {
        "status": 400,
        "data": {
            "status": 400,
            "message": "Could not patch JSON."
        }
    }

$ cap-client permissions add -p 06b80c0a3d234de4ad13f4b31b14ffd4 -u not-exist@test.org -r read
    
    [ERROR] Unexpected error.


# ISSUES TO FIX:
permissions: the data sent are not in the format expected from CAP

clone deposit

get/get-shared should work in the same way