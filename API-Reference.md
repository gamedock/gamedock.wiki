## Content

- [/activities](#activities)
	- [Retrieve a collection of activities](#getactivities)
- [/applications](#applications)
	- [Retrieve a collection of applications](#getapplications)
	- [Create an application](#postapplication)
	- [Retrieve a single application](#getapplication)
	- [Update an application](#putapplication)
	- [Delete an application](#deleteapplication)
- [/endusers](#endusers)
	- [Retrieve a collection of end users](#getendusers)
	- [Create an end user](#postenduser)
	- [Retrieve a single end user](#getenduser)
	- [Update an end user](#putenduser)
	- [Delete an end user](#deleteenduser)
- [/events](#events)
	- [Post an event](#postevent)
- [/games](#games)
	- [Retrieve a collection of games](#getgames)
	- [Create a game](#postgame)
	- [Retrieve a single game](#getgame)
	- [Update a game](#putgame)
	- [Delete a game](#deletegame)
- [/leaderboards](#leaderboards)
	- [Retrieve a collection of leaderboards](#getleaderboards)
	- [Create a leaderboard](#postleaderboard)
	- [Retrieve a single leaderboard](#getleaderboard)
	- [Update a leaderboard](#putleaderboard)
	- [Delete a leaderboard](#deleteleaderboard)
- [/metrics](#metrics)
	- [Retrieve a collection of metrics](#getmetrics)
	- [Create a metric](#postmetric)
	- [Retrieve a single metric](#getmetric)
	- [Update a metric](#putmetric)
	- [Delete a metric](#deletemetric)
- [/organizations](#organizations)
	- [Retrieve a collection of organizations](#getorganizations)
	- [Create an organization](#postorganization)
	- [Retrieve a single organization](#getorganization)
	- [Update an organization](#putorganization)
	- [Delete an organization](#deleteorganization)
- [/plays](#plays)
	- [Retrieve a collection of plays](#getplays)
	- [Create a play](#postplay)
	- [Retrieve a single play](#getplay)
	- [Update a play](#putplay)
	- [Delete a play](#deleteplay)
- [/points](#points)
	- [Retrieve a collection of points](#getpoints)
	- [Create a point](#postpoint)
	- [Retrieve a single point](#getpoint)
	- [Update a point](#putpoint)
	- [Delete a point](#deletepoint)
- [/rules](#rules)
	- [Retrieve a collection of rules](#getrules)
	- [Create a rule](#postrule)
	- [Retrieve a single rule](#getrule)
	- [Update a rule](#putrule)
	- [Delete a rule](#deleterule)
- [/scopes](#scopes)
	- [Retrieve a collection of scopes](#getscopes)
	- [Create a scope](#postscope)
	- [Retrieve a single scope](#getscope)
	- [Update a scope](#putscope)
	- [Delete a scope](#deletescope)
- [/scores](#scores)
	- [Retrieve a collection of scores](#getscores)
- [/sets](#sets)
	- [Retrieve a collection of sets](#getsets)
	- [Create a set](#postset)
	- [Retrieve a single set](#getset)
	- [Update a set](#putset)
	- [Delete a set](#deleteset)
- [/states](#states)
	- [Retrieve a collection of states](#getstates)
	- [Create a state](#poststate)
	- [Retrieve a single state](#getstate)
	- [Update a state](#putstate)
	- [Delete a state](#deletestate)
- [/teammates](#teammates)
	- [Retrieve a collection of teammates](#getteammates)
	- [Create a teammate](#postteammate)
	- [Retrieve a single teammate](#getteammate)
	- [Update a teammate](#putteammate)
	- [Delete a teammate](#deleteteammate)
- [/teams](#teams)
	- [Retrieve a collection of teams](#getteams)
	- [Create a team](#postteam)
	- [Retrieve a single team](#getteam)
	- [Update a team](#putteam)
	- [Delete a team](#deleteteam)
- [/traits](#traits)
	- [Retrieve a collection of traits](#gettraits)
	- [Create a trait](#posttrait)
	- [Retrieve a single trait](#gettrait)
	- [Update a trait](#puttrait)
	- [Delete a trait](#deletetrait)

## /activities <a name="activities"></a>

### Retrieve a collection of activities <a name="getactivities"></a>

* **URL**

  /activities/:id?game=&character=

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

   `game=[integer]`

   `character=[string]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "timestamp": {
          "type": "integer"
        },
        "character": {
          "type": "object"
        },
        "play": {
          "type": "object"
        },
        "changes": {
          "type": "object",
          "properties": {
            "locals": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "character": {
                    "type": "object"
                  },
                  "metric": {
                    "type": "object"
                  },
                  "delta": {
                    "object"
                  }
                }
              }
            },
            "globals": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "character": {
                    "type": "object"
                  },
                  "metric": {
                    "type": "object"
                  },
                  "delta": {
                    "object"
                  }
                }
              }
            }
          }
        }
      }
    }
    ```

*  **Example**

   **Response:**

   ```json
    [
      {
        "timestamp": 1469656823784,
        "character": {
          "type": "player",
          "href": "http://localhost:8080/api/players/1",
          "createdAt": 1469653986893,
          "updatedAt": 1469656823784,
          "game": {
            "href": "http://localhost:8080/api/games/1",
            "createdAt": 1469653634736,
            "updatedAt": 1469656823783,
            "parent": "http://localhost:8080/api/organizations/1",
            "name": "Star Wars",
            "description": "A gamification of the Star Wars project.",
            "picture": "no picture yet",
            "tags": [
              "game",
              "project",
              "star wars"
            ]
          },
          "enduser": {
            "href": "http://localhost:8080/api/endusers/1",
            "createdAt": 1469653628477,
            "updatedAt": 1469653986897,
            "parent": "http://localhost:8080/api/organizations/1",
            "firstName": "Luke",
            "lastName": "Skywalker",
            "email": "luke.skywalker@starwars.com",
            "picture": "no picture yet"
          }
        },
        "play": {
          "href": "http://localhost:8080/api/plays/1",
          "createdAt": 1469655536014,
          "updatedAt": 1469656823784,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Usage",
          "description": "A Jedi uses the Force",
          "picture": "no picture yet",
          "tags": [
            "play",
            "jedi",
            "usage",
            "force"
          ]
        },
        "changes": {
          "locals": [
            {
              "character": {
                "type": "player",
                "href": "http://localhost:8080/api/players/1",
                "createdAt": 1469653986893,
                "updatedAt": 1469656823784,
                "game": {
                  "href": "http://localhost:8080/api/games/1",
                  "createdAt": 1469653634736,
                  "updatedAt": 1469656823783,
                  "parent": "http://localhost:8080/api/organizations/1",
                  "name": "Star Wars",
                  "description": "A gamification of the Star Wars project.",
                  "picture": "no picture yet",
                  "tags": [
                    "game",
                    "project",
                    "star wars"
                  ]
                },
                "enduser": {
                  "href": "http://localhost:8080/api/endusers/1",
                  "createdAt": 1469653628477,
                  "updatedAt": 1469653986897,
                  "parent": "http://localhost:8080/api/organizations/1",
                  "firstName": "Luke",
                  "lastName": "Skywalker",
                  "email": "luke.skywalker@starwars.com",
                  "picture": "no picture yet"
                }
              },
              "metric": {
                "type": "point",
                "href": "http://localhost:8080/api/points/1",
                "createdAt": 1469653855846,
                "updatedAt": 1469654124804,
                "parent": "http://localhost:8080/api/games/1",
                "name": "Force Point",
                "description": "A point describing a unit of the Force.",
                "picture": "no picture yet",
                "tags": [
                  "unit",
                  "force",
                  "point"
                ],
                "constraints": {
                  "default": 5,
                  "min": 0,
                  "max": 100
                }
              },
              "delta": {
                "type": "point",
                "old": 5,
                "new": 10
              }
            },
            {
              "character": {
                "type": "player",
                "href": "http://localhost:8080/api/players/1",
                "createdAt": 1469653986893,
                "updatedAt": 1469656823784,
                "game": {
                  "href": "http://localhost:8080/api/games/1",
                  "createdAt": 1469653634736,
                  "updatedAt": 1469656823783,
                  "parent": "http://localhost:8080/api/organizations/1",
                  "name": "Star Wars",
                  "description": "A gamification of the Star Wars project.",
                  "picture": "no picture yet",
                  "tags": [
                    "game",
                    "project",
                    "star wars"
                  ]
                },
                "enduser": {
                  "href": "http://localhost:8080/api/endusers/1",
                  "createdAt": 1469653628477,
                  "updatedAt": 1469653986897,
                  "parent": "http://localhost:8080/api/organizations/1",
                  "firstName": "Luke",
                  "lastName": "Skywalker",
                  "email": "luke.skywalker@starwars.com",
                  "picture": "no picture yet"
                }
              },
              "metric": {
                "href": "http://localhost:8080/api/states/3",
                "createdAt": 1469653879341,
                "updatedAt": 1469654124804,
                "parent": "http://localhost:8080/api/games/1",
                "type": "state",
                "name": "Jedi Ranks",
                "description": "A hierarchy of the progress of a Jedi",
                "picture": "no picture yet",
                "tags": [
                  "jedi",
                  "rank",
                  "state"
                ],
                "items": [
                  {
                    "name": "Jedi Padawan",
                    "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
                    "picture": "no picture yet"
                  },
                  {
                    "name": "Jedi Master",
                    "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                    "picture": "no picture yet"
                  },
                  {
                    "name": "Jedi Knight",
                    "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
                    "picture": "no picture yet"
                  }
                ]
              },
              "delta": {
                "type": "set",
                "old": {
                  "name": "Jedi Padawan",
                  "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
                  "picture": "no picture yet"
                },
                "new": {
                  "name": "Jedi Master",
                  "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                  "picture": "no picture yet"
                }
              }
            }
          ],
          "globals": []
        }
      }
    ]
   ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /applications <a name="applications"></a>

### Retrieve a collection of applications <a name="getapplications"></a>

* **URL**

  /applications

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema":  "http://json-schema.org/draft-03/schema",
      "type": "array",
      "list": {
        "type": "object",
        "properties": {
          "href": {
            "type": "string"
          },
          "createdAt": {
            "type": "date"
          },
          "updatedAt": {
            "type": "date"
          },
          "name": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/applications/1",
        "createdAt": 1428876188,
        "updatedAt": 1428876188,
        "name": "Star Wars"
      }
    ]
   ```

### Create an application <a name="postapplications"></a>

* **URL**

  /applications

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      }
    }
  }
  ```

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "name": {
          "type": "string"
        },
        "organizations": {
          "type": "array",
          "list": {
            "type": "object",
            "properties": {
              "href": {
                "type": "string"
              },
              "createdAt": {
                "type": "date"
              },
              "updatedAt": {
                "type": "date"
              },
              "name": {
                "type": "string"
              }
            }
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Star Wars"
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/applications/1",
      "createdAt": 1428876188,
      "updatedAt": 1428876188,
      "name": "Star Wars",
      "organizations": []
    }
   ```

### Retrieve a single application <a name="getapplication"></a>

* **URL**

  /applications/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "name": {
          "type": "string"
        },
        "organizations": {
          "type": "array",
          "list": {
            "type": "object",
            "properties": {
              "href": {
                "type": "string"
              },
              "createdAt": {
                "type": "date"
              },
              "updatedAt": {
                "type": "date"
              },
              "name": {
                "type": "string"
              }
            }
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/applications/1",
      "createdAt": 1428876188,
      "updatedAt": 1428876188,
      "name": "Star Wars",
      "organizations": [
        {
          "parent": "http://localhost:8080/api/applications/1",
          "href": "http://localhost:8080/api/organizations/1",
          "createdAt": 1428876188,
          "updatedAt": 1428876188,
          "name": "Rebel Alliance"
        }
      ]
    }
   ```

### Update an application <a name="putapplication"></a>

* **URL**

  /applications/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      }
    }
  }
  ```

* **Success Response:**
  
  * **Code:** 200 <br />
  
    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "name": {
          "type": "string"
        },
        "organizations": {
          "type": "array",
          "list": {
            "type": "object",
            "properties": {
              "href": {
                "type": "string"
              },
              "createdAt": {
                "type": "date"
              },
              "updatedAt": {
                "type": "date"
              },
              "name": {
                "type": "string"
              }
            }
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Star Wars"
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/applications/1",
      "createdAt": 1428876188,
      "updatedAt": 1428876188,
      "name": "Star Wars",
      "organizations": [
        {
          "parent": "http://localhost:8080/api/applications/1",
          "href": "http://localhost:8080/api/organizations/1",
          "createdAt": 1428876188,
          "updatedAt": 1428876188,
          "name": "Rebel Alliance"
        }
      ]
    }
   ```

### Delete an application <a name="deleteapplication"></a>

* **URL**

  /applications/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 404 NOT FOUND

## /endusers <a name="endusers"></a>

### Retrieve a collection of end users <a name="getendusers"></a>

* **URL**

  /endusers

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "firstName": {
          "type": "string"
        },
        "lastName": {
          "type": "string"
        },
        "email": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/endusers/1",
        "createdAt": 1469653628477,
        "updatedAt": 1469653628477,
        "parent": "http://localhost:8080/api/organizations/1",
        "firstName": "Luke",
        "lastName": "Skywalker",
        "email": "luke.skywalker@starwars.com",
        "picture": "no picture yet"
      }
    ]
   ```

### Create an end user <a name="postenduser"></a>

* **URL**

  /endusers

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "firstName": {
        "type": "string",
        "required": true
      },
      "lastName": {
        "type": "string",
        "required": true
      },
      "email": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "firstName": {
          "type": "string"
        },
        "lastName": {
          "type": "string"
        },
        "email": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "players": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "firstName": "Luke",
      "lastName": "Skywalker",
      "email": "luke.skywalker@starwars.com",
      "picture": "no picture yet"
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/endusers/1",
      "createdAt": 1469653628477,
      "updatedAt": 1469653986897,
      "parent": "http://localhost:8080/api/organizations/1",
      "firstName": "Luke",
      "lastName": "Skywalker",
      "email": "luke.skywalker@starwars.com",
      "picture": "no picture yet",
      "players": []
    }
   ```

### Retrieve a single end user <a name="getenduser"></a>

* **URL**

  /endusers/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "firstName": {
          "type": "string"
        },
        "lastName": {
          "type": "string"
        },
        "email": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "players": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/endusers/1",
      "createdAt": 1469653628477,
      "updatedAt": 1469653986897,
      "parent": "http://localhost:8080/api/organizations/1",
      "firstName": "Luke",
      "lastName": "Skywalker",
      "email": "luke.skywalker@starwars.com",
      "picture": "no picture yet",
      "players": [
        {
          "type": "player",
          "href": "http://localhost:8080/api/players/1",
          "createdAt": 1469653986893,
          "updatedAt": 1469653987153,
          "game": {
            "href": "http://localhost:8080/api/games/1",
            "createdAt": 1469653634736,
            "updatedAt": 1469653986897,
            "parent": "http://localhost:8080/api/organizations/1",
            "name": "Star Wars",
            "description": "Gamification of the Star Wars project.",
            "picture": "no picture yet",
            "tags": [
              "game",
              "project",
              "star wars"
            ]
          },
          "enduser": {
            "href": "http://localhost:8080/api/endusers/1",
            "createdAt": 1469653628477,
            "updatedAt": 1469653986897,
            "parent": "http://localhost:8080/api/organizations/1",
            "firstName": "Luke",
            "lastName": "Skywalker",
            "email": "luke.skywalker@starwars.com",
            "picture": "no picture yet"
          }
        }
      ]
    }
   ```

### Update an end user <a name="putenduser"></a>

* **URL**

  /endusers/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "firstName": {
        "type": "string",
        "required": true
      },
      "lastName": {
        "type": "string",
        "required": true
      },
      "email": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    
    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "firstName": {
          "type": "string"
        },
        "lastName": {
          "type": "string"
        },
        "email": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "players": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "firstName": "Luke",
      "lastName": "Skywalker",
      "email": "luke.skywalker@starwars.com",
      "picture": "no picture yet"
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/endusers/1",
      "createdAt": 1469653628477,
      "updatedAt": 1469653986897,
      "parent": "http://localhost:8080/api/organizations/1",
      "firstName": "Luke",
      "lastName": "Skywalker",
      "email": "luke.skywalker@starwars.com",
      "picture": "no picture yet",
      "players": [
        {
          "type": "player",
          "href": "http://localhost:8080/api/players/1",
          "createdAt": 1469653986893,
          "updatedAt": 1469653987153,
          "game": {
            "href": "http://localhost:8080/api/games/1",
            "createdAt": 1469653634736,
            "updatedAt": 1469653986897,
            "parent": "http://localhost:8080/api/organizations/1",
            "name": "Star Wars",
            "description": "Gamification of the Star Wars project.",
            "picture": "no picture yet",
            "tags": [
              "game",
              "project",
              "star wars"
            ]
          },
          "enduser": {
            "href": "http://localhost:8080/api/endusers/1",
            "createdAt": 1469653628477,
            "updatedAt": 1469653986897,
            "parent": "http://localhost:8080/api/organizations/1",
            "firstName": "Luke",
            "lastName": "Skywalker",
            "email": "luke.skywalker@starwars.com",
            "picture": "no picture yet"
          }
        }
      ]
    }
   ```

### Delete an end user <a name="deleteenduser"></a>

* **URL**

  /endusers/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /events <a name="events"></a>

### Post an event <a name="postevent"></a>

* **URL**

  /events

* **Method:**
  
  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "game": {
        "type": "integer",
        "required": true
      },
      "character": {
        "type": "integer",
        "required": true
      },
      "characterType": {
        "type": "string",
        "required": true
      },
      "play": {
        "type": "string",
        "required": true
      },
      "properties": {
        "type": "object",
        "required": true
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 200 <br />

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "array",
    "required": true,
    "list": {
      "timestamp": {
        "type": "integer"
      },
      "character": {
        "type": "object"
      },
      "play": {
        "type": "object"
      },
      "changes": {
        "type": "object",
        "properties": {
          "locals": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "character": {
                  "type": "object"
                },
                "metric": {
                  "type": "object"
                },
                "delta": {
                  "object"
                }
              }
            }
          },
          "globals": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "character": {
                  "type": "object"
                },
                "metric": {
                  "type": "object"
                },
                "delta": {
                  "object"
                }
              }
            }
          }
        }
      }
    }
  }
  ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY

*  **Example**

   **Request:**

   ```json
    {
      "game": 1,
      "character": 1,
      "characterType": "player",
      "play": 1,
      "timestamp": 12345,
      "properties": {"
        location": "Tatooine"
      }
    }
   ```

   **Response:**

   ```json
    [
      {
        "timestamp": 1469656823784,
        "character": {
          "type": "player",
          "href": "http://localhost:8080/api/players/1",
          "createdAt": 1469653986893,
          "updatedAt": 1469656823784,
          "game": {
            "href": "http://localhost:8080/api/games/1",
            "createdAt": 1469653634736,
            "updatedAt": 1469656823783,
            "parent": "http://localhost:8080/api/organizations/1",
            "name": "Star Wars",
            "description": "A gamification of the Star Wars project.",
            "picture": "no picture yet",
            "tags": [
              "game",
              "project",
              "star wars"
            ]
          },
          "enduser": {
            "href": "http://localhost:8080/api/endusers/1",
            "createdAt": 1469653628477,
            "updatedAt": 1469653986897,
            "parent": "http://localhost:8080/api/organizations/1",
            "firstName": "Luke",
            "lastName": "Skywalker",
            "email": "luke.skywalker@starwars.com",
            "picture": "no picture yet"
          }
        },
        "play": {
          "href": "http://localhost:8080/api/plays/1",
          "createdAt": 1469655536014,
          "updatedAt": 1469656823784,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Usage",
          "description": "A Jedi uses the Force",
          "picture": "no picture yet",
          "tags": [
            "play",
            "jedi",
            "usage",
            "force"
          ]
        },
        "changes": {
          "locals": [
            {
              "character": {
                "type": "player",
                "href": "http://localhost:8080/api/players/1",
                "createdAt": 1469653986893,
                "updatedAt": 1469656823784,
                "game": {
                  "href": "http://localhost:8080/api/games/1",
                  "createdAt": 1469653634736,
                  "updatedAt": 1469656823783,
                  "parent": "http://localhost:8080/api/organizations/1",
                  "name": "Star Wars",
                  "description": "A gamification of the Star Wars project.",
                  "picture": "no picture yet",
                  "tags": [
                    "game",
                    "project",
                    "star wars"
                  ]
                },
                "enduser": {
                  "href": "http://localhost:8080/api/endusers/1",
                  "createdAt": 1469653628477,
                  "updatedAt": 1469653986897,
                  "parent": "http://localhost:8080/api/organizations/1",
                  "firstName": "Luke",
                  "lastName": "Skywalker",
                  "email": "luke.skywalker@starwars.com",
                  "picture": "no picture yet"
                }
              },
              "metric": {
                "type": "point",
                "href": "http://localhost:8080/api/points/1",
                "createdAt": 1469653855846,
                "updatedAt": 1469654124804,
                "parent": "http://localhost:8080/api/games/1",
                "name": "Force Point",
                "description": "A point describing a unit of the Force.",
                "picture": "no picture yet",
                "tags": [
                  "unit",
                  "force",
                  "point"
                ],
                "constraints": {
                  "default": 5,
                  "min": 0,
                  "max": 100
                }
              },
              "delta": {
                "type": "point",
                "old": 5,
                "new": 10
              }
            }
          ],
          "globals": []
        }
      }
    ]
   ```

## /games <a name="games"></a>

### Retrieve a collection of games <a name="getgames"></a>

* **URL**

  /games

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/games/1",
        "createdAt": 1469665974214,
        "updatedAt": 1469666023991,
        "parent": "http://localhost:8080/api/organizations/1",
        "name": "Star Wars",
        "description": "Gamification of the Star Wars project.",
        "picture": "no picture yet",
        "tags": [
          "game",
          "project",
          "star wars"
        ]
      }
    ]
   ```

### Create a game <a name="postgame"></a>

* **URL**

  /games

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "plays": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "rules": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "players": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "metrics": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "teams": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "leaderboards": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "scopes": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Star Wars",
      "description": "Gamification of the Star Wars project.",
      "picture": "no picture yet",
      "tags": [
        "game",
        "star wars",
        "project"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/games/1",
      "createdAt": 1469665974214,
      "updatedAt": 1469666094363,
      "parent": "http://localhost:8080/api/organizations/1",
      "name": "Star Wars",
      "description": "Gamification of the Star Wars project.",
      "picture": "no picture yet",
      "tags": [
        "game",
        "project",
        "star wars"
      ],
      "plays": [],
      "rules": [],
      "players": [],
      "metrics": [],
      "teams": [],
      "leaderboards": [],
      "scopes": [],
      "traits": []
    }
   ```

### Retrieve a single game <a name="getgame"></a>

* **URL**

  /games/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "plays": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "rules": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "players": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "metrics": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "teams": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "leaderboards": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "scopes": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/games/1",
      "createdAt": 1469665974214,
      "updatedAt": 1469666094363,
      "parent": "http://localhost:8080/api/organizations/1",
      "name": "Star Wars",
      "description": "Gamification of the Star Wars project.",
      "picture": "no picture yet",
      "tags": [
        "game",
        "project",
        "star wars"
      ],
      "plays": [
        {
          "href": "http://localhost:8080/api/plays/1",
          "createdAt": 1469666006605,
          "updatedAt": 1469666006605,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Usage",
          "description": "A Jedi uses the Force",
          "picture": "no picture yet",
          "tags": [
            "play",
            "jedi",
            "usage",
            "force"
          ]
        }
      ],
      "rules": [
        {
          "href": "http://localhost:8080/api/rules/1",
          "createdAt": 1469666002429,
          "updatedAt": 1469666002429,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Skywalker Rule",
          "description": "A rule triggered only for Jedis named Skywalker.",
          "tags": [
            "skywalker",
            "rule",
            "force",
            "point"
          ],
          "conditions": [
            "function () {
              return $cast.user($self).lastName === 'Skywalker';
            }"
          ],
          "actions": [
            "function () {
              $self.scores.points('Force Point').value -= 5;
            }"
          ]
        }
      ],
      "players": [
        {
          "type": "player",
          "href": "http://localhost:8080/api/players/1",
          "createdAt": 1469666017415,
          "updatedAt": 1469666017598,
          "game": {
            "href": "http://localhost:8080/api/games/1",
            "createdAt": 1469665974214,
            "updatedAt": 1469666094363,
            "parent": "http://localhost:8080/api/organizations/1",
            "name": "Star Wars",
            "description": "Gamification of the Star Wars project.",
            "picture": "no picture yet",
            "tags": [
              "game",
              "project",
              "star wars"
            ]
          },
          "enduser": {
            "href": "http://localhost:8080/api/endusers/1",
            "createdAt": 1469665969291,
            "updatedAt": 1469666017420,
            "parent": "http://localhost:8080/api/organizations/1",
            "firstName": "Luke",
            "lastName": "Skywalker",
            "email": "luke.skywalker@starwars.com",
            "picture": "no picture yet"
          }
        }
      ],
      "metrics": [
        {
          "type": "point",
          "href": "http://localhost:8080/api/points/1",
          "createdAt": 1469665996644,
          "updatedAt": 1469666024091,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Point",
          "description": "A point describing a unit of the Force.",
          "picture": "no picture yet",
          "tags": [
            "unit",
            "force",
            "point"
          ],
          "constraints": {
            "def": 5,
            "min": 0,
            "max": 100
          }
        }
      ],
      "teams": [
        {
          "type": "team",
          "href": "http://localhost:8080/api/teams/1",
          "createdAt": 1469666023986,
          "updatedAt": 1469666024091,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Red Squadron Team",
          "description": "A starfighter squadron of X-wing starfighters",
          "picture": "no picture yet",
          "tags": [
            "starfighter",
            "team",
            "red squadron"
          ]
        }
      ],
      "leaderboards": [
        {
          "href": "http://localhost:8080/api/leaderboards/1",
          "createdAt": 1469666094361,
          "updatedAt": 1469666094361,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Points Leaderboard",
          "description": "A leaderboard which ranks Jedis according to their force points",
          "picture": "no picture yet",
          "formula": "function() { 
            return $self.scores.points('Force Point').value; 
          }",
          "capture": "function() { 
            return {force: $self.scores.points('Force Point').value};
          }",
          "tags": [
            "jedi",
            "leaderboard",
            "game",
            "force point",
            "ranking"
          ]
        }
      ],
      "scopes": [
        {
          "href": "http://localhost:8080/api/scopes/1",
          "createdAt": 1469665992473,
          "updatedAt": 1469666094363,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Scope",
          "description": "A scope applied to Jedis.",
          "predicate": "function () { return $self.traits['Jedi Trait'] != null; }",
          "tags": [
            "jedi",
            "scope"
          ]
        }
      ],
      "traits": [
        {
          "href": "http://localhost:8080/api/traits/1",
          "createdAt": 1469665980622,
          "updatedAt": 1469666023992,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Trait",
          "description": "A trait which describes Jedi properties",
          "picture": "no picture yet",
          "tags": [
            "jedi",
            "trait",
            "properties"
          ]
        }
      ]
    }
   ```

### Update a game <a name="putgame"></a>

* **URL**

  /games/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "plays": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "rules": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "players": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "metrics": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "teams": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "leaderboards": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "scopes": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Star Wars",
      "description": "Gamification of the Star Wars project.",
      "picture": "no picture yet",
      "tags": [
        "game",
        "star wars",
        "project"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/games/1",
      "createdAt": 1469665974214,
      "updatedAt": 1469666094363,
      "parent": "http://localhost:8080/api/organizations/1",
      "name": "Star Wars",
      "description": "Gamification of the Star Wars project.",
      "picture": "no picture yet",
      "tags": [
        "game",
        "project",
        "star wars"
      ],
      "plays": [
        {
          "href": "http://localhost:8080/api/plays/1",
          "createdAt": 1469666006605,
          "updatedAt": 1469666006605,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Usage",
          "description": "A Jedi uses the Force",
          "picture": "no picture yet",
          "tags": [
            "play",
            "jedi",
            "usage",
            "force"
          ]
        },
        {
          "href": "http://localhost:8080/api/plays/2",
          "createdAt": 1469666009486,
          "updatedAt": 1469666009486,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Usage",
          "description": "A Jedi uses the Force",
          "picture": "no picture yet",
          "tags": [
            "play",
            "jedi",
            "usage",
            "force"
          ]
        }
      ],
      "rules": [
        {
          "href": "http://localhost:8080/api/rules/1",
          "createdAt": 1469666002429,
          "updatedAt": 1469666002429,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Skywalker Rule",
          "description": "A rule triggered only for Jedis named Skywalker.",
          "tags": [
            "skywalker",
            "rule",
            "force",
            "point"
          ],
          "conditions": [
            "function () {
              return $cast.user($self).lastName === 'Skywalker';
            }"
          ],
          "actions": [
            "function () {
              $self.scores.points('Force Point').value -= 5;
            }"
          ]
        }
      ],
      "players": [
        {
          "type": "player",
          "href": "http://localhost:8080/api/players/1",
          "createdAt": 1469666017415,
          "updatedAt": 1469666017598,
          "game": {
            "href": "http://localhost:8080/api/games/1",
            "createdAt": 1469665974214,
            "updatedAt": 1469666094363,
            "parent": "http://localhost:8080/api/organizations/1",
            "name": "Star Wars",
            "description": "Gamification of the Star Wars project.",
            "picture": "no picture yet",
            "tags": [
              "game",
              "project",
              "star wars"
            ]
          },
          "enduser": {
            "href": "http://localhost:8080/api/endusers/1",
            "createdAt": 1469665969291,
            "updatedAt": 1469666017420,
            "parent": "http://localhost:8080/api/organizations/1",
            "firstName": "Luke",
            "lastName": "Skywalker",
            "email": "luke.skywalker@starwars.com",
            "picture": "no picture yet"
          }
        }
      ],
      "metrics": [
        {
          "type": "point",
          "href": "http://localhost:8080/api/points/1",
          "createdAt": 1469665996644,
          "updatedAt": 1469666024091,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Point",
          "description": "A point describing a unit of the Force.",
          "picture": "no picture yet",
          "tags": [
            "unit",
            "force",
            "point"
          ],
          "constraints": {
            "def": 5,
            "min": 0,
            "max": 100
          }
        }
      ],
      "teams": [
        {
          "type": "team",
          "href": "http://localhost:8080/api/teams/1",
          "createdAt": 1469666023986,
          "updatedAt": 1469666024091,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Red Squadron Team",
          "description": "A starfighter squadron of X-wing starfighters",
          "picture": "no picture yet",
          "tags": [
            "starfighter",
            "team",
            "red squadron"
          ]
        }
      ],
      "leaderboards": [
        {
          "href": "http://localhost:8080/api/leaderboards/1",
          "createdAt": 1469666094361,
          "updatedAt": 1469666094361,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Points Leaderboard",
          "description": "A leaderboard which ranks Jedis according to their force points",
          "picture": "no picture yet",
          "formula": "function() { 
            return $self.scores.points('Force Point').value;
          }",
          "capture": "function() { 
            return {force: $self.scores.points('Force Point').value};
          }",
          "tags": [
            "jedi",
            "leaderboard",
            "game",
            "force point",
            "ranking"
          ]
        }
      ],
      "scopes": [
        {
          "href": "http://localhost:8080/api/scopes/1",
          "createdAt": 1469665992473,
          "updatedAt": 1469666094363,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Scope",
          "description": "A scope applied to Jedis.",
          "predicate": "function () { return $self.traits['Jedi Trait'] != null; }",
          "tags": [
            "jedi",
            "scope"
          ]
        }
      ],
      "traits": [
        {
          "href": "http://localhost:8080/api/traits/1",
          "createdAt": 1469665980622,
          "updatedAt": 1469666023992,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Trait",
          "description": "A trait which describes Jedi properties",
          "picture": "no picture yet",
          "tags": [
            "jedi",
            "trait",
            "properties"
          ]
        }
      ]
    }
   ```

### Delete a game <a name="deletegame"></a>

* **URL**

  /games/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /leaderboards <a name="leaderboards"></a>

### Retrieve a collection of leaderboards <a name="getleaderboards"></a>

* **URL**

  /leaderboards

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "formula": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/leaderboards/1",
        "createdAt": 1469654868848,
        "updatedAt": 1469654868848,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Force Points Leaderboard",
        "description": "A leaderboard which ranks Jedis according to their force points",
        "picture": "no picture yet",
        "formula": "function() { 
            return $self.scores.points('Force Point').value;
        }",
        "capture": "function() { 
            return {force: $self.scores.points('Force Point').value};
        }",
        "tags": [
          "jedi",
          "leaderboard",
          "game",
          "force point",
          "ranking"
        ]
      }
    ]
   ```

### Create a leaderboard <a name="postleaderboard"></a>

* **URL**

  /leaderboards

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "formula": {
        "type": "string",
        "required": true
      },
      "capture": {
        "type": "string",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "formula": {
          "type": "string"
        },
        "team": {
          "type": "object"
        },
        "scope": {
          "type": "object"
        },
        "ranking": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Force Points Leaderboard",
      "description": "A leaderboard which ranks Jedis according to their force points",
      "picture": "no picture yet",
      "scope": 1,
      "formula": "function() { 
        return $self.scores.points('Force Point').value; 
      }",
      "capture": "function() { 
        return {force: $self.scores.points('Force Point').value}; 
      }",
      "tags": [
        "leaderboard",
        "jedi",
        "ranking",
        "force point"
      ]
    } 
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/leaderboards/1",
      "createdAt": 1469654868848,
      "updatedAt": 1469654868848,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Points Leaderboard",
      "description": "A leaderboard which ranks Jedis according to their force points",
      "picture": "no picture yet",
      "formula": "function() { 
        return $self.scores.points('Force Point').value; 
      }",
      "capture": "function() { 
        return {force: $self.scores.points('Force Point').value}; 
      }",
      "tags": [
        "jedi",
        "leaderboard",
        "game",
        "force point",
        "ranking"
      ],
      "team": null,
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469654868850,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "ranking": []
    }
   ```

### Retrieve a single leaderboard <a name="getleaderboard"></a>

* **URL**

  /leaderboards/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "formula": {
          "type": "string"
        },
        "team": {
          "type": "object"
        },
        "scope": {
          "type": "object"
        },
        "ranking": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/leaderboards/1",
      "createdAt": 1469654868848,
      "updatedAt": 1469654868848,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Points Leaderboard",
      "description": "A leaderboard which ranks Jedis according to their force points",
      "picture": "no picture yet",
      "formula": "function() { 
        return $self.scores.points('Force Point').value; 
      }",
      "capture": "function() { 
        return {force: $self.scores.points('Force Point').value}; 
      }",
      "tags": [
        "jedi",
        "leaderboard",
        "game",
        "force point",
        "ranking"
      ],
      "team": null,
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469654868850,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "ranking": [
        {
          "character": {
            "type": "player",
            "href": "http://localhost:8080/api/players/2",
            "name": "Anakin Skywalker"
          },
          "score": 15,
          "captured": {
            "force": 15
          },
          "rank": 1
        },
        {
          "character": {
            "type": "player",
            "href": "http://localhost:8080/api/players/1",
            "name": "Luke Skywalker"
          },
          "score": 10,
          "captured": {
            "force": 10
          },
          "rank": 2
        },
        {
          "character": {
            "type": "player",
            "href": "http://localhost:8080/api/players/3",
            "name": "Obi-Wan Kenobi"
          },
          "score": 5,
          "captured": {
            "force": 5
          },
          "rank": 3
        }
      ]
    }
   ```

### Update a leaderboard <a name="putleaderboard"></a>

* **URL**

  /leaderboards/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "formula": {
        "type": "string",
        "required": true
      },
      "capture": {
        "type": "string",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "formula": {
          "type": "string"
        },
        "team": {
          "type": "object"
        },
        "scope": {
          "type": "object"
        },
        "ranking": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Force Points Leaderboard",
      "description": "A leaderboard which ranks Jedis according to their force points",
      "picture": "no picture yet",
      "scope": 1,
      "formula": "function() { 
        return $self.scores.points('Force Point').value; 
      }",
      "capture": "function() { 
        return {force: $self.scores.points('Force Point').value}; 
      }",
      "tags": [
        "leaderboard",
        "jedi",
        "ranking",
        "force point"
      ]
    } 
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/leaderboards/1",
      "createdAt": 1469654868848,
      "updatedAt": 1469654868848,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Points Leaderboard",
      "description": "A leaderboard which ranks Jedis according to their force points",
      "picture": "no picture yet",
      "formula": "function() { 
        return $self.scores.points('Force Point').value; 
      }",
      "capture": "function() { 
        return {force: $self.scores.points('Force Point').value}; 
      }",
      "tags": [
        "jedi",
        "leaderboard",
        "game",
        "force point",
        "ranking"
      ],
      "team": null,
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469654868850,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "ranking": []
    }
   ```

### Delete a leaderboard <a name="deleteleaderboard"></a>

* **URL**

  /leaderboards/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /metrics <a name="metrics"></a>

### Retrieve a collection of metrics <a name="getmetrics"></a>

* **URL**

  /metrics

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/points/1",
        "createdAt": 1469653855846,
        "updatedAt": 1469654124804,
        "parent": "http://localhost:8080/api/games/1",
        "type": "point",
        "name": "Force Point",
        "description": "A point describing a unit of the Force.",
        "picture": "no picture yet",
        "tags": [
          "unit",
          "force",
          "point"
        ],
        "constraints": {
          "def": 5,
          "min": 0,
          "max": 100
        }
      },
      {
        "href": "http://localhost:8080/api/sets/2",
        "createdAt": 1469653870918,
        "updatedAt": 1469654124804,
        "parent": "http://localhost:8080/api/games/1",
        "type": "set",
        "name": "Lightsaber Set",
        "description": "A set of jedi lightsabers",
        "picture": "no picture yet",
        "tags": [
          "jedi",
          "set",
          "lightsaber"
        ],
        "items": [
          {
            "name": "Double-bladed Lightsaber",
            "description": "Features a blade emitted from both ends",
            "picture": "no picture yet",
            "constraints": {
              "def": 1,
              "min": 0,
              "max": 3
            }
          },
          {
            "name": "Single-bladed Lightsaber",
            "description": "A basic Lightsaber",
            "picture": "no picture yet",
            "constraints": {
              "def": 2,
              "min": 0,
              "max": 5
            }
          },
          {
            "name": "Lightsaber pike",
            "description": "Features two plasma blades on each side",
            "picture": "no picture yet",
            "constraints": {
              "def": 0,
              "min": 0,
              "max": 1
            }
          }
        ]
      },
      {
        "href": "http://localhost:8080/api/states/3",
        "createdAt": 1469653879341,
        "updatedAt": 1469654124804,
        "parent": "http://localhost:8080/api/games/1",
        "type": "state",
        "name": "Jedi Ranks",
        "description": "A hierarchy of the progress of a Jedi",
        "picture": "no picture yet",
        "tags": [
          "jedi",
          "rank",
          "state"
        ],
        "items": [
          {
            "name": "Jedi Padawan",
            "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
            "picture": "no picture yet"
          },
          {
            "name": "Jedi Master",
            "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
            "picture": "no picture yet"
          },
          {
            "name": "Jedi Knight",
            "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
            "picture": "no picture yet"
          }
        ]
      },
    ]
   ```

### Create a metric <a name="postmetric"></a>

* **URL**

  /metrics

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "constraints": {
        "type": "object",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

  OR

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

  OR

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }    
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "point",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": 1, 
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      },
      "tags": [
        "point",
        "force",
        "unit"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "point",
      "href": "http://localhost:8080/api/points/1",
      "createdAt": 1469653855846,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "unit",
        "force",
        "point"
      ],
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      }
    }
   ```

   OR

   **Request:**

   ```json
    {
      "type": "set",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Single-bladed Lightsaber", 
          "description": "A basic Lightsaber",
          "picture": "no picture yet", 
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Double-bladed Lightsaber", 
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet", 
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        },
        {
          "name": "Lightsaber pike", 
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet", 
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        }
      ],
      "tags": [
        "set",
        "lightsaber",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "set",
      "href": "http://localhost:8080/api/sets/2",
      "createdAt": 1469653870918,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "set",
        "lightsaber"
      ],
      "items": [
        {
          "name": "Single-bladed Lightsaber",
          "description": "A basic Lightsaber",
          "picture": "no picture yet",
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Lightsaber pike",
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet",
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        },
        {
          "name": "Double-bladed Lightsaber",
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet",
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        }
      ]
    }
   ```

   OR

   **Request:**

   ```json
    {
      "type": "state",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master", 
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ],
      "tags": [
        "state",
        "rank",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "state",
      "href": "http://localhost:8080/api/states/3",
      "createdAt": 1469653879341,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "rank",
        "state"
      ],
      "items": [
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master",
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ]
    }
   ```

### Retrieve a single metric <a name="getmetric"></a>

* **URL**

  /metrics/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }    
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "type": "point",
      "href": "http://localhost:8080/api/points/1",
      "createdAt": 1469653855846,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "unit",
        "force",
        "point"
      ],
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      }
    }
   ```

   OR

   **Response:**

   ```json
    {
      "type": "set",
      "href": "http://localhost:8080/api/sets/2",
      "createdAt": 1469653870918,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "set",
        "lightsaber"
      ],
      "items": [
        {
          "name": "Single-bladed Lightsaber",
          "description": "A basic Lightsaber",
          "picture": "no picture yet",
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Lightsaber pike",
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet",
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        },
        {
          "name": "Double-bladed Lightsaber",
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet",
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        }
      ]
    }
   ```

   OR

   **Response:**

   ```json
    {
      "type": "state",
      "href": "http://localhost:8080/api/states/3",
      "createdAt": 1469653879341,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "rank",
        "state"
      ],
      "items": [
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master",
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ]
    }
   ```

### Update a metric <a name="putmetric"></a>

* **URL**

  /metrics/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "constraints": {
        "type": "object",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

  OR

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

  OR

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }    
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

    OR

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "point",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": 1, 
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      },
      "tags": [
        "point",
        "force",
        "unit"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "point",
      "href": "http://localhost:8080/api/points/1",
      "createdAt": 1469653855846,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "unit",
        "force",
        "point"
      ],
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      }
    }
   ```

   OR

   **Request:**

   ```json
    {
      "type": "set",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Single-bladed Lightsaber", 
          "description": "A basic Lightsaber",
          "picture": "no picture yet", 
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Double-bladed Lightsaber", 
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet", 
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        },
        {
          "name": "Lightsaber pike", 
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet", 
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        }
      ],
      "tags": [
        "set",
        "lightsaber",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "set",
      "href": "http://localhost:8080/api/sets/2",
      "createdAt": 1469653870918,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "set",
        "lightsaber"
      ],
      "items": [
        {
          "name": "Single-bladed Lightsaber",
          "description": "A basic Lightsaber",
          "picture": "no picture yet",
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Lightsaber pike",
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet",
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        },
        {
          "name": "Double-bladed Lightsaber",
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet",
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        }
      ]
    }
   ```

   OR

   **Request:**

   ```json
    {
      "type": "state",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master", 
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ],
      "tags": [
        "state",
        "rank",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "state",
      "href": "http://localhost:8080/api/states/3",
      "createdAt": 1469653879341,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "rank",
        "state"
      ],
      "items": [
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master",
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ]
    }
   ```

### Delete a metric <a name="deletemetric"></a>

* **URL**

  /metrics/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /organizations <a name="organizations"></a>

### Retrieve a collection of organizations <a name="getorganizations"></a>

* **URL**

  /organizations

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/organizations/1",
        "createdAt": 1469653575071,
        "updatedAt": 1469653575071,
        "parent": "http://localhost:8080/api/applications/1",
        "name": "Rebel Alliance"
      }
    ]
   ```

### Create an organization <a name="postorganization"></a>

* **URL**

  /organizations

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properies": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "endusers": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "games": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Rebel Alliance"
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/organizations/1",
      "createdAt": 1469653575071,
      "updatedAt": 1469653634738,
      "parent": "http://localhost:8080/api/applications/1",
      "name": "Rebel Alliance",
      "endusers": [],
      "games": []
    }
   ```

### Retrieve a single organization <a name="getorganization"></a>

* **URL**

  /organizations/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properies": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "endusers": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "games": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/organizations/1",
      "createdAt": 1469653575071,
      "updatedAt": 1469653634738,
      "parent": "http://localhost:8080/api/applications/1",
      "name": "Rebel Alliance",
      "endusers": [
        {
          "href": "http://localhost:8080/api/endusers/1",
          "createdAt": 1469653628477,
          "updatedAt": 1469653628477,
          "parent": "http://localhost:8080/api/organizations/1",
          "firstName": "Luke",
          "lastName": "Skywalker",
          "email": "luke.skywalker@starwars.com",
          "picture": "no picture yet"
        }
      ],
      "games": [
        {
          "href": "http://localhost:8080/api/games/1",
          "createdAt": 1469653634736,
          "updatedAt": 1469653634736,
          "parent": "http://localhost:8080/api/organizations/1",
          "name": "Star Wars",
          "description": "Gamification of the Star Wars project.",
          "picture": "no picture yet",
          "tags": [
            "game",
            "project",
            "star wars"
          ]
        }
      ]
    }
   ```

### Update an organization <a name="putorganization"></a>

* **URL**

  /organizations/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properies": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "endusers": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "games": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Rebel Alliance"
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/organizations/1",
      "createdAt": 1469653575071,
      "updatedAt": 1469653634738,
      "parent": "http://localhost:8080/api/applications/1",
      "name": "Rebel Alliance",
      "endusers": [
        {
          "href": "http://localhost:8080/api/endusers/1",
          "createdAt": 1469653628477,
          "updatedAt": 1469653628477,
          "parent": "http://localhost:8080/api/organizations/1",
          "firstName": "Luke",
          "lastName": "Skywalker",
          "email": "luke.skywalker@starwars.com",
          "picture": "no picture yet"
        }
      ],
      "games": [
        {
          "href": "http://localhost:8080/api/games/1",
          "createdAt": 1469653634736,
          "updatedAt": 1469653634736,
          "parent": "http://localhost:8080/api/organizations/1",
          "name": "Star Wars",
          "description": "Gamification of the Star Wars project.",
          "picture": "no picture yet",
          "tags": [
            "game",
            "project",
            "star wars"
          ]
        }
      ]
    }
   ```

### Delete an organization <a name="deleteorganization"></a>

* **URL**

  /organizations/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /plays <a name="plays"></a>

### Retrieve a collection of plays <a name="getplays"></a>

* **URL**

  /plays

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/plays/1",
        "createdAt": 1469655536014,
        "updatedAt": 1469655536014,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Force Usage",
        "description": "A Jedi uses the Force",
        "picture": "no picture yet",
        "tags": [
          "play",
          "jedi",
          "usage",
          "force"
        ]
      }
    ]
   ```

### Create a play <a name="postplay"></a>

* **URL**

  /plays

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "rules": {
        "type": "array",
        "required": true,
        "items": {
          "type": "integer"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "rules": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Force Usage",
      "description": "A Jedi uses the Force",
      "picture": "no picture yet",
      "rules": [1],
      "tags": [
        "play",
        "jedi",
        "force",
        "usage"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/plays/1",
      "createdAt": 1469655536014,
      "updatedAt": 1469655536014,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Usage",
      "description": "A Jedi uses the Force",
      "picture": "no picture yet",
      "tags": [
        "play",
        "jedi",
        "usage",
        "force"
      ],
      "rules": [
        {
          "href": "http://localhost:8080/api/rules/1",
          "createdAt": 1469655231129,
          "updatedAt": 1469655231129,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Skywalker Rule",
          "description": "A rule triggered only for Jedis named Skywalker.",
          "tags": [
            "skywalker",
            "rule",
            "force",
            "point"
          ],
          "conditions": [
            "function () {
              return $cast.user($self).lastName === 'Skywalker';
            }"
          ],
          "actions": [
            "function () {
              $self.scores.points('Force Point').value -= 5;
            }"
          ]
        }
      ]
    }
   ```

### Retrieve a single play <a name="getplay"></a>

* **URL**

  /plays/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "rules": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/plays/1",
      "createdAt": 1469655536014,
      "updatedAt": 1469655536014,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Usage",
      "description": "A Jedi uses the Force",
      "picture": "no picture yet",
      "tags": [
        "play",
        "jedi",
        "usage",
        "force"
      ],
      "rules": [
        {
          "href": "http://localhost:8080/api/rules/1",
          "createdAt": 1469655231129,
          "updatedAt": 1469655231129,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Skywalker Rule",
          "description": "A rule triggered only for Jedis named Skywalker.",
          "tags": [
            "skywalker",
            "rule",
            "force",
            "point"
          ],
          "conditions": [
            "function () {
              return $cast.user($self).lastName === 'Skywalker';
            }"
          ],
          "actions": [
            "function () {
              $self.scores.points('Force Point').value -= 5;
            }"
          ]
        }
      ]
    }
   ```

### Update a play <a name="putplay"></a>

* **URL**

  /plays/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "rules": {
        "type": "array",
        "required": true,
        "items": {
          "type": "integer"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "rules": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Force Usage",
      "description": "A Jedi uses the Force",
      "picture": "no picture yet",
      "rules": [1],
      "tags": [
        "play",
        "jedi",
        "force",
        "usage"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/plays/1",
      "createdAt": 1469655536014,
      "updatedAt": 1469655536014,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Usage",
      "description": "A Jedi uses the Force",
      "picture": "no picture yet",
      "tags": [
        "play",
        "jedi",
        "usage",
        "force"
      ],
      "rules": [
        {
          "href": "http://localhost:8080/api/rules/1",
          "createdAt": 1469655231129,
          "updatedAt": 1469655231129,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Skywalker Rule",
          "description": "A rule triggered only for Jedis named Skywalker.",
          "tags": [
            "skywalker",
            "rule",
            "force",
            "point"
          ],
          "conditions": [
            "function () {
              return $cast.user($self).lastName === 'Skywalker';
            }"
          ],
          "actions": [
            "function () {
              $self.scores.points('Force Point').value -= 5;
            }"
          ]
        }
      ]
    }
   ```

### Delete a play <a name="deleteplay"></a>

* **URL**

  /plays/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /points <a name="points"></a>

### Retrieve a collection of points <a name="getpoints"></a>

* **URL**

  /points

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/points/1",
        "createdAt": 1469653855846,
        "updatedAt": 1469654124804,
        "parent": "http://localhost:8080/api/games/1",
        "type": "point",
        "name": "Force Point",
        "description": "A point describing a unit of the Force.",
        "picture": "no picture yet",
        "tags": [
          "unit",
          "force",
          "point"
        ],
        "constraints": {
          "def": 5,
          "min": 0,
          "max": 100
        }
      }
    ]
   ```

### Create a point <a name="postpoint"></a>

* **URL**

  /points

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "constraints": {
        "type": "object",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }    
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "point",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": 1, 
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      },
      "tags": [
        "point",
        "force",
        "unit"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "point",
      "href": "http://localhost:8080/api/points/1",
      "createdAt": 1469653855846,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "unit",
        "force",
        "point"
      ],
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      }
    }
   ```

### Retrieve a single point <a name="getpoint"></a>

* **URL**

  /points/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "type": "point",
      "href": "http://localhost:8080/api/points/1",
      "createdAt": 1469653855846,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "unit",
        "force",
        "point"
      ],
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      }
    }
   ```

### Update a point <a name="putpoint"></a>

* **URL**

  /points/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "constraints": {
        "type": "object",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "constraints": {
          "type": "object"
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "point",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": 1, 
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      },
      "tags": [
        "point",
        "force",
        "unit"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "point",
      "href": "http://localhost:8080/api/points/1",
      "createdAt": 1469653855846,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Force Point",
      "description": "A point describing a unit of the Force.",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "unit",
        "force",
        "point"
      ],
      "constraints": {
        "def": 5,
        "min": 0,
        "max": 100
      }
    }
   ```

### Delete a point <a name="deletepoint"></a>

* **URL**

  /points/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /rules <a name="rules"></a>

### Retrieve a collection of rules <a name="getrules"></a>

* **URL**

  /rules

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "conditions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "actions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }

    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/rules/1",
        "createdAt": 1469655231129,
        "updatedAt": 1469655231129,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Skywalker Rule",
        "description": "A rule triggered only for Jedis named Skywalker.",
        "tags": [
          "skywalker",
          "rule",
          "force",
          "point"
        ],
        "conditions": [
          "function () {
            return $cast.user($self).lastName === 'Skywalker';
          }"
        ],
        "actions": [
          "function () {
            $self.scores.points('Force Point').value -= 5;
          }"
        ]
      }
    ]
   ```

### Create a rule <a name="postrule"></a>

* **URL**

  /rules

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "conditions": {
        "type": "array",
        "items": {
          "type": "string"
        }
      },
      "actions": {
        "type": "array",
        "items": {
          "type": "string"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "conditions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "actions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }

    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Skywalker Rule",
      "description": "A rule triggered only for Jedis named Skywalker.",
      "conditions": [
        "function () {
          return $cast.user($self).lastName === 'Skywalker';
        }"
      ],
      "actions": [
        "function () {
          $self.scores.points('Force Point').value -= 5;
        }"
      ]
      "tags": [
        "rule",
        "skywalker",
        "force",
        "point"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/rules/1",
      "createdAt": 1469655231129,
      "updatedAt": 1469655231129,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Skywalker Rule",
      "description": "A rule triggered only for Jedis named Skywalker.",
      "tags": [
        "skywalker",
        "rule",
        "force",
        "point"
      ],
      "conditions": [
        "function () {
          return $cast.user($self).lastName === 'Skywalker';
        }"
      ],
      "actions": [
        "function () {
          $self.scores.points('Force Point').value -= 5;
        }"
      ]
    }
   ```

### Retrieve a single rule <a name="getrule"></a>

* **URL**

  /rules/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "conditions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "actions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }

    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/rules/1",
      "createdAt": 1469655231129,
      "updatedAt": 1469655231129,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Skywalker Rule",
      "description": "A rule triggered only for Jedis named Skywalker.",
      "tags": [
        "skywalker",
        "rule",
        "force",
        "point"
      ],
      "conditions": [
        "function () {
          return $cast.user($self).lastName === 'Skywalker';
        }"
      ],
      "actions": [
        "function () {
          $self.scores.points('Force Point').value -= 5;
        }"
      ]
    }
   ```

### Update a rule <a name="putrule"></a>

* **URL**

  /rules/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "conditions": {
        "type": "array",
        "items": {
          "type": "string"
        }
      },
      "actions": {
        "type": "array",
        "items": {
          "type": "string"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "conditions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "actions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }

    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Skywalker Rule",
      "description": "A rule triggered only for Jedis named Skywalker.",
      "conditions": [
        "function () {
          return $cast.user($self).lastName === 'Skywalker';
        }"
      ],
      "actions": [
        "function () {
          $self.scores.points('Force Point').value -= 5;
        }"
      ],
      "tags": [
        "rule",
        "skywalker",
        "force",
        "point"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/rules/1",
      "createdAt": 1469655231129,
      "updatedAt": 1469655231129,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Skywalker Rule",
      "description": "A rule triggered only for Jedis named Skywalker.",
      "tags": [
        "skywalker",
        "rule",
        "force",
        "point"
      ],
      "conditions": [
        "function () {
          return $cast.user($self).lastName === 'Skywalker';
        }"
      ],
      "actions": [
        "function () {
          $self.scores.points('Force Point').value -= 5;
        }"
      ]
    }
   ```

### Delete a rule <a name="deleterule"></a>

* **URL**

  /rules/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /scopes <a name="scopes"></a>

### Retrieve a collection of scopes <a name="getscopes"></a>

* **URL**

  /scopes

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "predicate": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469654868850,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      }
    ]
   ```

### Create a scope <a name="postscope"></a>

* **URL**

  /scopes

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "traits": {
        "type": "array",
        "items": {
          "type": "integer"
        }
      },
      "predicate": {
        "type": "string",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "predicate": {
          "type": "string"
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Jedi Scope",
      "description": "A scope applied to Jedis.",
      "traits": [1],
      "predicate": "function () { 
        return $self.traits['Jedi Trait'] != null;
      }",
      "tags": [
        "scope",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/scopes/1",
      "createdAt": 1469653846007,
      "updatedAt": 1469654868850,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Scope",
      "description": "A scope applied to Jedis.",
      "predicate": "function () { 
        return $self.traits['Jedi Trait'] != null;
      }",
      "tags": [
        "jedi",
        "scope"
      ],
      "traits": [
        {
          "href": "http://localhost:8080/api/traits/1",
          "createdAt": 1469653760502,
          "updatedAt": 1469654124703,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Trait",
          "description": "A trait which describes Jedi properties",
          "picture": "no picture yet",
          "tags": [
            "jedi",
            "trait",
            "properties"
          ]
        }
      ]
    }
   ```

### Retrieve a single scope <a name="getscope"></a>

* **URL**

  /scopes/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "predicate": {
          "type": "string"
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/scopes/1",
      "createdAt": 1469653846007,
      "updatedAt": 1469654868850,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Scope",
      "description": "A scope applied to Jedis.",
      "predicate": "function () { 
        return $self.traits['Jedi Trait'] != null;
      }",
      "tags": [
        "jedi",
        "scope"
      ],
      "traits": [
        {
          "href": "http://localhost:8080/api/traits/1",
          "createdAt": 1469653760502,
          "updatedAt": 1469654124703,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Trait",
          "description": "A trait which describes Jedi properties",
          "picture": "no picture yet",
          "tags": [
            "jedi",
            "trait",
            "properties"
          ]
        }
      ]
    }
   ```

### Update a scope <a name="putscope"></a>

* **URL**

  /scopes/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "traits": {
        "type": "array",
        "items": {
          "type": "integer"
        }
      },
      "predicate": {
        "type": "string",
        "required": true
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "predicate": {
          "type": "string"
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Jedi Scope",
      "description": "A scope applied to Jedis.",
      "traits": [1],
      "predicate": "function () { 
        return $self.traits['Jedi Trait'] != null;
      }",
      "tags": [
        "scope",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/scopes/1",
      "createdAt": 1469653846007,
      "updatedAt": 1469654868850,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Scope",
      "description": "A scope applied to Jedis.",
      "predicate": "function () { 
        return $self.traits['Jedi Trait'] != null;
      }",
      "tags": [
        "jedi",
        "scope"
      ],
      "traits": [
        {
          "href": "http://localhost:8080/api/traits/1",
          "createdAt": 1469653760502,
          "updatedAt": 1469654124703,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Trait",
          "description": "A trait which describes Jedi properties",
          "picture": "no picture yet",
          "tags": [
            "jedi",
            "trait",
            "properties"
          ]
        }
      ]
    }
   ```

### Delete a scope <a name="deletescope"></a>

* **URL**

  /scopes/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /scores <a name="scores"></a>

### Retrieve a collection of scores <a name="getscores"></a>

* **URL**

  /scores/:id?game=&character=

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

   `game=[integer]`

   `character=[string]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**

    ```json
      {
        "$schema": "http://json-schema.org/draft-03/schema",
        "type": "array",
        "required": true,
        "list": {
          "score": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "metric": {
                  "type": "object"
                },
                "value": {
                  "type": "integer"
                }
              }
            }
          }
        }
      }
    ```

    OR

    ```json
      {
        "$schema": "http://json-schema.org/draft-03/schema",
        "type": "array",
        "required": true,
        "list": {
          "score": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "metric": {
                  "type": "object"
                },
                "items": {
                  "type": "array",
                  "items": {
                    "type": "object"
                  }
                }
              }
            }
          }
        }
      }
    ```

    OR

    ```json
      {
        "$schema": "http://json-schema.org/draft-03/schema",
        "type": "array",
        "required": true,
        "list": {
          "score": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "metric": {
                  "type": "object"
                },
                "item": {
                  "type": "object"
                }
              }
            }
          }
        }
      }
    ```

*  **Example**

   **Response:**

   ```json
    [
      {
        "metric": {
          "type": "point",
          "href": "http://localhost:8080/api/points/1",
          "createdAt": 1469653855846,
          "updatedAt": 1469654124804,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Force Point",
          "description": "A point describing a unit of the Force.",
          "picture": "no picture yet",
          "tags": [
            "unit",
            "force",
            "point"
          ],
          "constraints": {
            "def": 5,
            "min": 0,
            "max": 100
          }
        },
        "value": 5
      },
      {
        "metric": {
          "type": "set",
          "href": "http://localhost:8080/api/sets/2",
          "createdAt": 1469653870918,
          "updatedAt": 1469654124804,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Lightsaber Set",
          "description": "A set of jedi lightsabers",
          "picture": "no picture yet",
          "tags": [
            "jedi",
            "set",
            "lightsaber"
          ],
          "items": [
            {
              "name": "Double-bladed Lightsaber",
              "description": "Features a blade emitted from both ends",
              "picture": "no picture yet",
              "constraints": {
                "def": 1,
                "min": 0,
                "max": 3
              }
            },
            {
              "name": "Lightsaber pike",
              "description": "Features two plasma blades on each side",
              "picture": "no picture yet",
              "constraints": {
                "def": 0,
                "min": 0,
                "max": 1
              }
            },
            {
              "name": "Single-bladed Lightsaber",
              "description": "A basic Lightsaber",
              "picture": "no picture yet",
              "constraints": {
                "def": 2,
                "min": 0,
                "max": 5
              }
            }
          ]
        },
        "items": [
          {
            "item": {
              "name": "Double-bladed Lightsaber",
              "description": "Features a blade emitted from both ends",
              "picture": "no picture yet",
              "constraints": {
                "def": 1,
                "min": 0,
                "max": 3
              }
            },
            "count": 1
          },
          {
            "item": {
              "name": "Single-bladed Lightsaber",
              "description": "A basic Lightsaber",
              "picture": "no picture yet",
              "constraints": {
                "def": 2,
                "min": 0,
                "max": 5
              }
            },
            "count": 2
          },
          {
            "item": {
              "name": "Lightsaber pike",
              "description": "Features two plasma blades on each side",
              "picture": "no picture yet",
              "constraints": {
                "def": 0,
                "min": 0,
                "max": 1
              }
            },
            "count": 0
          }
        ]
      },
      {
        "metric": {
          "type": "state",
          "href": "http://localhost:8080/api/states/3",
          "createdAt": 1469653879341,
          "updatedAt": 1469654124804,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Jedi Ranks",
          "description": "An hierarchy of the progress of a Jedi",
          "picture": "no picture yet",
          "tags": [
            "jedi",
            "rank",
            "state"
          ],
          "items": [
            {
              "name": "Jedi Padawan",
              "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
              "picture": "no picture yet"
            },
            {
              "name": "Jedi Knight",
              "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
              "picture": "no picture yet"
            },
            {
              "name": "Jedi Master",
              "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
              "picture": "no picture yet"
            }
          ]
        },
        "item": {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        }
      }
    ]
   ```

## /sets <a name="sets"></a>

### Retrieve a collection of sets <a name="getsets"></a>

* **URL**

  /sets

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/sets/2",
        "createdAt": 1469653870918,
        "updatedAt": 1469654124804,
        "parent": "http://localhost:8080/api/games/1",
        "type": "set",
        "name": "Lightsaber Set",
        "description": "A set of jedi lightsabers",
        "picture": "no picture yet",
        "tags": [
          "jedi",
          "set",
          "lightsaber"
        ],
        "items": [
          {
            "name": "Double-bladed Lightsaber",
            "description": "Features a blade emitted from both ends",
            "picture": "no picture yet",
            "constraints": {
              "def": 1,
              "min": 0,
              "max": 3
            }
          },
          {
            "name": "Single-bladed Lightsaber",
            "description": "A basic Lightsaber",
            "picture": "no picture yet",
            "constraints": {
              "def": 2,
              "min": 0,
              "max": 5
            }
          },
          {
            "name": "Lightsaber pike",
            "description": "Features two plasma blades on each side",
            "picture": "no picture yet",
            "constraints": {
              "def": 0,
              "min": 0,
              "max": 1
            }
          }
        ]
      }
    ]
   ```

### Create a set <a name="postset"></a>

* **URL**

  /sets

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "set",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Single-bladed Lightsaber", 
          "description": "A basic Lightsaber",
          "picture": "no picture yet", 
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Double-bladed Lightsaber", 
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet", 
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        },
        {
          "name": "Lightsaber pike", 
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet", 
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        }
      ],
      "tags": [
        "set",
        "lightsaber",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "set",
      "href": "http://localhost:8080/api/sets/2",
      "createdAt": 1469653870918,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "set",
        "lightsaber"
      ],
      "items": [
        {
          "name": "Single-bladed Lightsaber",
          "description": "A basic Lightsaber",
          "picture": "no picture yet",
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Lightsaber pike",
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet",
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        },
        {
          "name": "Double-bladed Lightsaber",
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet",
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        }
      ]
    }
   ```

### Retrieve a single set <a name="getset"></a>

* **URL**

  /sets/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "type": "set",
      "href": "http://localhost:8080/api/sets/2",
      "createdAt": 1469653870918,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "set",
        "lightsaber"
      ],
      "items": [
        {
          "name": "Single-bladed Lightsaber",
          "description": "A basic Lightsaber",
          "picture": "no picture yet",
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Lightsaber pike",
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet",
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        },
        {
          "name": "Double-bladed Lightsaber",
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet",
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        }
      ]
    }
   ```

### Update a set <a name="putset"></a>

* **URL**

  /sets/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "set",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Single-bladed Lightsaber", 
          "description": "A basic Lightsaber",
          "picture": "no picture yet", 
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Double-bladed Lightsaber", 
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet", 
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        },
        {
          "name": "Lightsaber pike", 
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet", 
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        }
      ],
      "tags": [
        "set",
        "lightsaber",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "set",
      "href": "http://localhost:8080/api/sets/2",
      "createdAt": 1469653870918,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Lightsaber Set",
      "description": "A set of jedi lightsabers",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "set",
        "lightsaber"
      ],
      "items": [
        {
          "name": "Single-bladed Lightsaber",
          "description": "A basic Lightsaber",
          "picture": "no picture yet",
          "constraints": {
            "def": 2,
            "min": 0,
            "max": 5
          }
        },
        {
          "name": "Lightsaber pike",
          "description": "Features two plasma blades on each side",
          "picture": "no picture yet",
          "constraints": {
            "def": 0,
            "min": 0,
            "max": 1
          }
        },
        {
          "name": "Double-bladed Lightsaber",
          "description": "Features a blade emitted from both ends",
          "picture": "no picture yet",
          "constraints": {
            "def": 1,
            "min": 0,
            "max": 3
          }
        }
      ]
    }
   ```

### Delete a set <a name="deleteset"></a>

* **URL**

  /sets/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /states <a name="states"></a>

### Retrieve a collection of states <a name="getstates"></a>

* **URL**

  /states

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/states/3",
        "createdAt": 1469653879341,
        "updatedAt": 1469654124804,
        "parent": "http://localhost:8080/api/games/1",
        "type": "state",
        "name": "Jedi Ranks",
        "description": "A hierarchy of the progress of a Jedi",
        "picture": "no picture yet",
        "tags": [
          "jedi",
          "rank",
          "state"
        ],
        "items": [
          {
            "name": "Jedi Padawan",
            "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
            "picture": "no picture yet"
          },
          {
            "name": "Jedi Master",
            "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
            "picture": "no picture yet"
          },
          {
            "name": "Jedi Knight",
            "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
            "picture": "no picture yet"
          }
        ]
      }
    ]
   ```

### Create a state <a name="poststate"></a>

* **URL**

  /states

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "state",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master", 
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ],
      "tags": [
        "state",
        "rank",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "state",
      "href": "http://localhost:8080/api/states/3",
      "createdAt": 1469653879341,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "rank",
        "state"
      ],
      "items": [
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master",
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ]
    }
   ```

### Retrieve a single state <a name="getstate"></a>

* **URL**

  /states/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "type": "state",
      "href": "http://localhost:8080/api/states/3",
      "createdAt": 1469653879341,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "rank",
        "state"
      ],
      "items": [
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master",
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ]
    }
   ```

### Update a state <a name="putstate"></a>

* **URL**

  /states/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "scope": {
        "type": "integer",
        "required": true
      },
      "items": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "scope": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "type": "state",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": 1,
      "items": [
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master", 
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ],
      "tags": [
        "state",
        "rank",
        "jedi"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "type": "state",
      "href": "http://localhost:8080/api/states/3",
      "createdAt": 1469653879341,
      "updatedAt": 1469654124804,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Ranks",
      "description": "A hierarchy of the progress of a Jedi",
      "picture": "no picture yet",
      "scope": {
        "href": "http://localhost:8080/api/scopes/1",
        "createdAt": 1469653846007,
        "updatedAt": 1469653879348,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Scope",
        "description": "A scope applied to Jedis.",
        "predicate": "function () { 
            return $self.traits['Jedi Trait'] != null; 
        }",
        "tags": [
          "jedi",
          "scope"
        ]
      },
      "tags": [
        "jedi",
        "rank",
        "state"
      ],
      "items": [
        {
          "name": "Jedi Knight",
          "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Padawan",
          "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
          "picture": "no picture yet"
        },
        {
          "name": "Jedi Master",
          "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
          "picture": "no picture yet"
        }
      ]
    }
   ```

### Delete a state <a name="deletestate"></a>

* **URL**

  /states/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /teammates <a name="teammates"></a>

### Retrieve a collection of teammates <a name="getteammates"></a>

* **URL**

  /teammates

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `team=[integer]`
   
   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "team": {
          "type": "object"
        },
        "player": {
          "type": "object"
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/teammates/1",
        "createdAt": 1469654124699,
        "updatedAt": 1469654124803,
        "team": {
          "type": "team",
          "href": "http://localhost:8080/api/teams/1",
          "createdAt": 1469654120216,
          "updatedAt": 1469654124702,
          "parent": "http://localhost:8080/api/games/1",
          "name": "Red Squadron Team",
          "description": "A starfighter squadron of X-wing starfighters",
          "picture": "no picture yet",
          "tags": [
            "starfighter",
            "team",
            "red squadron"
          ]
        },
        "player": {
          "type": "player",
          "href": "http://localhost:8080/api/players/1",
          "createdAt": 1469653986893,
          "updatedAt": 1469654124702,
          "game": {
            "href": "http://localhost:8080/api/games/1",
            "createdAt": 1469653634736,
            "updatedAt": 1469654120220,
            "parent": "http://localhost:8080/api/organizations/1",
            "name": "Star Wars",
            "description": "Gamification of the Star Wars project.",
            "picture": "no picture yet",
            "tags": [
              "game",
              "project",
              "star wars"
            ]
          },
          "enduser": {
            "href": "http://localhost:8080/api/endusers/1",
            "createdAt": 1469653628477,
            "updatedAt": 1469653986897,
            "parent": "http://localhost:8080/api/organizations/1",
            "firstName": "Luke",
            "lastName": "Skywalker",
            "email": "luke.skywalker@starwars.com",
            "picture": "no picture yet"
          }
        }
      }
    ]
   ```

### Create a teammate <a name="postteammate"></a>

* **URL**

  /teammates

* **Method:**

  `POST`

*  **URL Params**

   **Required:**
 
   `team=[integer]`

   `player=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "traits": {
        "type": "array",
        "items": {
          "type": "object"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "team": {
          "type": "object"
        },
        "player": {
          "type": "object"
        },
        "scores": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "traits": [{
        "id": 2, 
        "values": {
          "color": "red",
          "number": 5
        } 
      }]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/teammates/1",
      "createdAt": 1469654124699,
      "updatedAt": 1469654124803,
      "team": {
        "type": "team",
        "href": "http://localhost:8080/api/teams/1",
        "createdAt": 1469654120216,
        "updatedAt": 1469654124702,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Red Squadron Team",
        "description": "A starfighter squadron of X-wing starfighters",
        "picture": "no picture yet",
        "tags": [
          "starfighter",
          "team",
          "red squadron"
        ]
      },
      "player": {
        "type": "player",
        "href": "http://localhost:8080/api/players/1",
        "createdAt": 1469653986893,
        "updatedAt": 1469654124702,
        "game": {
          "href": "http://localhost:8080/api/games/1",
          "createdAt": 1469653634736,
          "updatedAt": 1469654120220,
          "parent": "http://localhost:8080/api/organizations/1",
          "name": "Star Wars",
          "description": "Gamification of the Star Wars project.",
          "picture": "no picture yet",
          "tags": [
            "game",
            "project",
            "star wars"
          ]
        },
        "enduser": {
          "href": "http://localhost:8080/api/endusers/1",
          "createdAt": 1469653628477,
          "updatedAt": 1469653986897,
          "parent": "http://localhost:8080/api/organizations/1",
          "firstName": "Luke",
          "lastName": "Skywalker",
          "email": "luke.skywalker@starwars.com",
          "picture": "no picture yet"
        }
      },
      "scores": [
        {
          "type": "point",
          "metric": {
            "type": "point",
            "href": "http://localhost:8080/api/points/1",
            "createdAt": 1469653855846,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Force Point",
            "description": "A point describing a unit of the Force.",
            "picture": "no picture yet",
            "tags": [
              "unit",
              "force",
              "point"
            ],
            "constraints": {
              "def": 5,
              "min": 0,
              "max": 100
            }
          },
          "value": 5
        },
        {
          "type": "set",
          "metric": {
            "type": "set",
            "href": "http://localhost:8080/api/sets/2",
            "createdAt": 1469653870918,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Lightsaber Set",
            "description": "A set of jedi lightsabers",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "set",
              "lightsaber"
            ],
            "items": [
              {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              }
            ]
          },
          "items": [
            {
              "item": {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              "count": 1
            },
            {
              "item": {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              },
              "count": 2
            },
            {
              "item": {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              "count": 0
            }
          ]
        },
        {
          "type": "state",
          "metric": {
            "type": "state",
            "href": "http://localhost:8080/api/states/3",
            "createdAt": 1469653879341,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Jedi Ranks",
            "description": "A hierarchy of the progress of a Jedi",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "rank",
              "state"
            ],
            "items": [
              {
                "name": "Jedi Padawan",
                "description": "Becomes a Jedi Padawan aftersuccessfully completing 'fundamental training'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Knight",
                "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Master",
                "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                "picture": "no picture yet"
              }
            ]
          },
          "item": null
        }
      ],
      "traits": {
        "Startfighter Trait": {
          "color": "red",
          "number": 5
        }
      }
    }
   ```

### Retrieve a single teammate <a name="getteammate"></a>

* **URL**

  /teammates/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "team": {
          "type": "object"
        },
        "player": {
          "type": "object"
        },
        "scores": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/teammates/1",
      "createdAt": 1469654124699,
      "updatedAt": 1469654124803,
      "team": {
        "type": "team",
        "href": "http://localhost:8080/api/teams/1",
        "createdAt": 1469654120216,
        "updatedAt": 1469654124702,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Red Squadron Team",
        "description": "A starfighter squadron of X-wing starfighters",
        "picture": "no picture yet",
        "tags": [
          "starfighter",
          "team",
          "red squadron"
        ]
      },
      "player": {
        "type": "player",
        "href": "http://localhost:8080/api/players/1",
        "createdAt": 1469653986893,
        "updatedAt": 1469654124702,
        "game": {
          "href": "http://localhost:8080/api/games/1",
          "createdAt": 1469653634736,
          "updatedAt": 1469654120220,
          "parent": "http://localhost:8080/api/organizations/1",
          "name": "Star Wars",
          "description": "Gamification of the Star Wars project.",
          "picture": "no picture yet",
          "tags": [
            "game",
            "project",
            "star wars"
          ]
        },
        "enduser": {
          "href": "http://localhost:8080/api/endusers/1",
          "createdAt": 1469653628477,
          "updatedAt": 1469653986897,
          "parent": "http://localhost:8080/api/organizations/1",
          "firstName": "Luke",
          "lastName": "Skywalker",
          "email": "luke.skywalker@starwars.com",
          "picture": "no picture yet"
        }
      },
      "scores": [
        {
          "type": "point",
          "metric": {
            "type": "point",
            "href": "http://localhost:8080/api/points/1",
            "createdAt": 1469653855846,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Force Point",
            "description": "A point describing a unit of the Force.",
            "picture": "no picture yet",
            "tags": [
              "unit",
              "force",
              "point"
            ],
            "constraints": {
              "def": 5,
              "min": 0,
              "max": 100
            }
          },
          "value": 5
        },
        {
          "type": "set",
          "metric": {
            "type": "set",
            "href": "http://localhost:8080/api/sets/2",
            "createdAt": 1469653870918,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Lightsaber Set",
            "description": "A set of jedi lightsabers",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "set",
              "lightsaber"
            ],
            "items": [
              {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              }
            ]
          },
          "items": [
            {
              "item": {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              "count": 1
            },
            {
              "item": {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              },
              "count": 2
            },
            {
              "item": {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              "count": 0
            }
          ]
        },
        {
          "type": "state",
          "metric": {
            "type": "state",
            "href": "http://localhost:8080/api/states/3",
            "createdAt": 1469653879341,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Jedi Ranks",
            "description": "A hierarchy of the progress of a Jedi",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "rank",
              "state"
            ],
            "items": [
              {
                "name": "Jedi Padawan",
                "description": "Becomes a Jedi Padawan aftersuccessfully completing 'fundamental training'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Knight",
                "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Master",
                "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                "picture": "no picture yet"
              }
            ]
          },
          "item": null
        }
      ],
      "traits": {
        "Startfighter Trait": {
          "color": "red",
          "number": 5
        }
      }
    }
   ```

### Update a teammate <a name="putteammate"></a>

* **URL**

  /teammates/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "traits": {
        "type": "array",
        "items": {
          "type": "object"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "team": {
          "type": "object"
        },
        "player": {
          "type": "object"
        },
        "scores": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "traits": [{ 
        "id": 2, 
        "values": {
          "color": "red",
          "number": 5
        } 
      }]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/teammates/1",
      "createdAt": 1469654124699,
      "updatedAt": 1469654124803,
      "team": {
        "type": "team",
        "href": "http://localhost:8080/api/teams/1",
        "createdAt": 1469654120216,
        "updatedAt": 1469654124702,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Red Squadron Team",
        "description": "A starfighter squadron of X-wing starfighters",
        "picture": "no picture yet",
        "tags": [
          "starfighter",
          "team",
          "red squadron"
        ]
      },
      "player": {
        "type": "player",
        "href": "http://localhost:8080/api/players/1",
        "createdAt": 1469653986893,
        "updatedAt": 1469654124702,
        "game": {
          "href": "http://localhost:8080/api/games/1",
          "createdAt": 1469653634736,
          "updatedAt": 1469654120220,
          "parent": "http://localhost:8080/api/organizations/1",
          "name": "Star Wars",
          "description": "Gamification of the Star Wars project.",
          "picture": "no picture yet",
          "tags": [
            "game",
            "project",
            "star wars"
          ]
        },
        "enduser": {
          "href": "http://localhost:8080/api/endusers/1",
          "createdAt": 1469653628477,
          "updatedAt": 1469653986897,
          "parent": "http://localhost:8080/api/organizations/1",
          "firstName": "Luke",
          "lastName": "Skywalker",
          "email": "luke.skywalker@starwars.com",
          "picture": "no picture yet"
        }
      },
      "scores": [
        {
          "type": "point",
          "metric": {
            "type": "point",
            "href": "http://localhost:8080/api/points/1",
            "createdAt": 1469653855846,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Force Point",
            "description": "A point describing a unit of the Force.",
            "picture": "no picture yet",
            "tags": [
              "unit",
              "force",
              "point"
            ],
            "constraints": {
              "def": 5,
              "min": 0,
              "max": 100
            }
          },
          "value": 5
        },
        {
          "type": "set",
          "metric": {
            "type": "set",
            "href": "http://localhost:8080/api/sets/2",
            "createdAt": 1469653870918,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Lightsaber Set",
            "description": "A set of jedi lightsabers",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "set",
              "lightsaber"
            ],
            "items": [
              {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              }
            ]
          },
          "items": [
            {
              "item": {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              "count": 1
            },
            {
              "item": {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              },
              "count": 2
            },
            {
              "item": {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              "count": 0
            }
          ]
        },
        {
          "type": "state",
          "metric": {
            "type": "state",
            "href": "http://localhost:8080/api/states/3",
            "createdAt": 1469653879341,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Jedi Ranks",
            "description": "A hierarchy of the progress of a Jedi",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "rank",
              "state"
            ],
            "items": [
              {
                "name": "Jedi Padawan",
                "description": "Becomes a Jedi Padawan aftersuccessfully completing 'fundamental training'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Knight",
                "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Master",
                "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                "picture": "no picture yet"
              }
            ]
          },
          "item": null
        }
      ],
      "traits": {
        "Startfighter Trait": {
          "color": "red",
          "number": 5
        }
      }
    }
   ```

### Delete a teammate <a name="deleteteammate"></a>

* **URL**

  /teammates/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /teams <a name="teams"></a>

### Retrieve a collection of teams <a name="getteams"></a>

* **URL**

  /teams

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/teams/1",
        "createdAt": 1469654120216,
        "updatedAt": 1469654124702,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Red Squadron Team",
        "description": "A starfighter squadron of X-wing starfighters",
        "picture": "no picture yet",
        "tags": [
          "starfighter",
          "team",
          "red squadron"
        ]
      }
    ]
   ```

### Create a team <a name="postteam"></a>

* **URL**

  /teams

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "traits": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }

  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "teammates": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "scores": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Red Squadron Team",
      "description": "A starfighter squadron of X-wing starfighters",
      "picture": "no picture yet",
      "traits": [{
        "id": 3,
        "values": {
          "leader": "Red Leader"
        }
      }],
      "tags": [
        "team",
        "red squadron",
        "starfighter"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/teams/1",
      "createdAt": 1469654120216,
      "updatedAt": 1469654124702,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Red Squadron Team",
      "description": "A starfighter squadron of X-wing starfighters",
      "picture": "no picture yet",
      "teammates": [],
      "scores": [
        {
          "type": "point",
          "metric": {
            "type": "point",
            "href": "http://localhost:8080/api/points/1",
            "createdAt": 1469653855846,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Force Point",
            "description": "A point describing a unit of the Force.",
            "picture": "no picture yet",
            "tags": [
              "unit",
              "force",
              "point"
            ],
            "constraints": {
              "def": 5,
              "min": 0,
              "max": 100
            }
          },
          "value": 5
        },
        {
          "type": "set",
          "metric": {
            "type": "set",
            "href": "http://localhost:8080/api/sets/2",
            "createdAt": 1469653870918,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Lightsaber Set",
            "description": "A set of jedi lightsabers",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "set",
              "lightsaber"
            ],
            "items": [
              {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              }
            ]
          },
          "items": [
            {
              "item": {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              "count": 1
            },
            {
              "item": {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              },
              "count": 2
            },
            {
              "item": {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              "count": 0
            }
          ]
        },
        {
          "type": "state",
          "metric": {
            "type": "state",
            "href": "http://localhost:8080/api/states/3",
            "createdAt": 1469653879341,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Jedi Ranks",
            "description": "A hierarchy of the progress of a Jedi",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "rank",
              "state"
            ],
            "items": [
              {
                "name": "Jedi Padawan",
                "description": "Becomes a Jedi Padawan after successfully completing 'fundamental training'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Knight",
                "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Master",
                "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                "picture": "no picture yet"
              }
            ]
          },
          "item": null
        }
      ],
      "traits": {
        "Squadron Trait": {
          "leader": "Red Leader"
        }
      },
      "tags": [
        "starfighter",
        "team",
        "red squadron"
      ]
    }
   ```

### Retrieve a single team <a name="getteam"></a>

* **URL**

  /teams/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "teammates": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "scores": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/teammates/1",
      "createdAt": 1469654124699,
      "updatedAt": 1469654124803,
      "team": {
        "type": "team",
        "href": "http://localhost:8080/api/teams/1",
        "createdAt": 1469654120216,
        "updatedAt": 1469654124702,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Red Squadron Team",
        "description": "A starfighter squadron of X-wing starfighters",
        "picture": "no picture yet",
        "tags": [
          "starfighter",
          "team",
          "red squadron"
        ]
      },
      "player": {
        "type": "player",
        "href": "http://localhost:8080/api/players/1",
        "createdAt": 1469653986893,
        "updatedAt": 1469654124702,
        "game": {
          "href": "http://localhost:8080/api/games/1",
          "createdAt": 1469653634736,
          "updatedAt": 1469654120220,
          "parent": "http://localhost:8080/api/organizations/1",
          "name": "Star Wars",
          "description": "Gamification of the Star Wars project.",
          "picture": "no picture yet",
          "tags": [
            "game",
            "project",
            "star wars"
          ]
        },
        "enduser": {
          "href": "http://localhost:8080/api/endusers/1",
          "createdAt": 1469653628477,
          "updatedAt": 1469653986897,
          "parent": "http://localhost:8080/api/organizations/1",
          "firstName": "Luke",
          "lastName": "Skywalker",
          "email": "luke.skywalker@starwars.com",
          "picture": "no picture yet"
        }
      },
      "scores": [
        {
          "type": "point",
          "metric": {
            "type": "point",
            "href": "http://localhost:8080/api/points/1",
            "createdAt": 1469653855846,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Force Point",
            "description": "A point describing a unit of the Force.",
            "picture": "no picture yet",
            "tags": [
              "unit",
              "force",
              "point"
            ],
            "constraints": {
              "def": 5,
              "min": 0,
              "max": 100
            }
          },
          "value": 5
        },
        {
          "type": "set",
          "metric": {
            "type": "set",
            "href": "http://localhost:8080/api/sets/2",
            "createdAt": 1469653870918,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Lightsaber Set",
            "description": "A set of jedi lightsabers",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "set",
              "lightsaber"
            ],
            "items": [
              {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              }
            ]
          },
          "items": [
            {
              "item": {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              "count": 1
            },
            {
              "item": {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              },
              "count": 2
            },
            {
              "item": {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              "count": 0
            }
          ]
        },
        {
          "type": "state",
          "metric": {
            "type": "state",
            "href": "http://localhost:8080/api/states/3",
            "createdAt": 1469653879341,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Jedi Ranks",
            "description": "A hierarchy of the progress of a Jedi",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "rank",
              "state"
            ],
            "items": [
              {
                "name": "Jedi Padawan",
                "description": "Becomes a Jedi Padawan aftersuccessfully completing 'fundamental training'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Knight",
                "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Master",
                "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                "picture": "no picture yet"
              }
            ]
          },
          "item": null
        }
      ],
      "traits": {
        "Squadron Trait": {
          "leader": "Red Leader"
        }
      }
    }
   ```

### Update a team <a name="putteam"></a>

* **URL**

  /teams/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "traits": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }

  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "object",
      "required": true,
      "properties": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "teammates": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "scores": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "traits": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Red Squadron Team",
      "description": "A starfighter squadron of X-wing starfighters",
      "picture": "no picture yet",
      "traits": [{
        "id": 3,
        "values": {
          "leader": "Red Leader"
        }
      }],
      "tags": [
        "team",
        "red squadron",
        "starfighter"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/teammates/1",
      "createdAt": 1469654124699,
      "updatedAt": 1469654124803,
      "team": {
        "type": "team",
        "href": "http://localhost:8080/api/teams/1",
        "createdAt": 1469654120216,
        "updatedAt": 1469654124702,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Red Squadron Team",
        "description": "A starfighter squadron of X-wing starfighters",
        "picture": "no picture yet",
        "tags": [
          "starfighter",
          "team",
          "red squadron"
        ]
      },
      "player": {
        "type": "player",
        "href": "http://localhost:8080/api/players/1",
        "createdAt": 1469653986893,
        "updatedAt": 1469654124702,
        "game": {
          "href": "http://localhost:8080/api/games/1",
          "createdAt": 1469653634736,
          "updatedAt": 1469654120220,
          "parent": "http://localhost:8080/api/organizations/1",
          "name": "Star Wars",
          "description": "Gamification of the Star Wars project.",
          "picture": "no picture yet",
          "tags": [
            "game",
            "project",
            "star wars"
          ]
        },
        "enduser": {
          "href": "http://localhost:8080/api/endusers/1",
          "createdAt": 1469653628477,
          "updatedAt": 1469653986897,
          "parent": "http://localhost:8080/api/organizations/1",
          "firstName": "Luke",
          "lastName": "Skywalker",
          "email": "luke.skywalker@starwars.com",
          "picture": "no picture yet"
        }
      },
      "scores": [
        {
          "type": "point",
          "metric": {
            "type": "point",
            "href": "http://localhost:8080/api/points/1",
            "createdAt": 1469653855846,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Force Point",
            "description": "A point describing a unit of the Force.",
            "picture": "no picture yet",
            "tags": [
              "unit",
              "force",
              "point"
            ],
            "constraints": {
              "def": 5,
              "min": 0,
              "max": 100
            }
          },
          "value": 5
        },
        {
          "type": "set",
          "metric": {
            "type": "set",
            "href": "http://localhost:8080/api/sets/2",
            "createdAt": 1469653870918,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Lightsaber Set",
            "description": "A set of jedi lightsabers",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "set",
              "lightsaber"
            ],
            "items": [
              {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              }
            ]
          },
          "items": [
            {
              "item": {
                "name": "Double-bladed Lightsaber",
                "description": "Features a blade emitted from both ends",
                "picture": "no picture yet",
                "constraints": {
                  "def": 1,
                  "min": 0,
                  "max": 3
                }
              },
              "count": 1
            },
            {
              "item": {
                "name": "Single-bladed Lightsaber",
                "description": "A basic Lightsaber",
                "picture": "no picture yet",
                "constraints": {
                  "def": 2,
                  "min": 0,
                  "max": 5
                }
              },
              "count": 2
            },
            {
              "item": {
                "name": "Lightsaber pike",
                "description": "Features two plasma blades on each side",
                "picture": "no picture yet",
                "constraints": {
                  "def": 0,
                  "min": 0,
                  "max": 1
                }
              },
              "count": 0
            }
          ]
        },
        {
          "type": "state",
          "metric": {
            "type": "state",
            "href": "http://localhost:8080/api/states/3",
            "createdAt": 1469653879341,
            "updatedAt": 1469654124804,
            "parent": "http://localhost:8080/api/games/1",
            "name": "Jedi Ranks",
            "description": "A hierarchy of the progress of a Jedi",
            "picture": "no picture yet",
            "tags": [
              "jedi",
              "rank",
              "state"
            ],
            "items": [
              {
                "name": "Jedi Padawan",
                "description": "Becomes a Jedi Padawan aftersuccessfully completing 'fundamental training'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Knight",
                "description": "Becomes a Jedi Knight after successfully completing 'the trials'",
                "picture": "no picture yet"
              },
              {
                "name": "Jedi Master",
                "description": "Becomes a Jedi Master after successfully training a Padawan learner to Knight status",
                "picture": "no picture yet"
              }
            ]
          },
          "item": null
        }
      ],
      "traits": {
        "Squadron Trait": {
          "leader": "Red Leader"
        }
      }
    }
   ```

### Delete a team <a name="deleteteam"></a>

* **URL**

  /teams/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

## /traits <a name="traits"></a>

### Retrieve a collection of traits <a name="gettraits"></a>

* **URL**

  /traits

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**
 
   `page=[numeric]`

   `size=[numeric]`

   `sort=[alphabetic]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `X-Pagination-Page`
    
    `X-Pagination-Page-Size`
    
    `X-Pagination-Page-Total`

  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

*  **Example**

   **Response:**

   ```json
    [
      {
        "href": "http://localhost:8080/api/traits/1",
        "createdAt": 1469653760502,
        "updatedAt": 1469654124703,
        "parent": "http://localhost:8080/api/games/1",
        "name": "Jedi Trait",
        "description": "A trait which describes Jedi properties",
        "picture": "no picture yet",
        "tags": [
          "jedi",
          "trait",
          "properties"
        ]
      }
    ]
   ```

### Create a trait <a name="posttrait"></a>

* **URL**

  /traits

* **Method:**

  `POST`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "properties": {
        "type": "object"
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Headers** <br />
    
    `Location`

  * **Code:** 201 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "properties": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Jedi Trait",
      "description": "A trait which describes Jedi properties",
      "picture": "no picture yet",
      "properties": {
        "master": "",
        "apprentices": []
      },
      "tags": [
        "trait",
        "jedi",
        "properties"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/traits/1",
      "createdAt": 1469653760502,
      "updatedAt": 1469654124703,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Trait",
      "description": "A trait which describes Jedi properties",
      "picture": "no picture yet",
      "tags": [
        "jedi",
        "trait",
        "properties"
      ],
      "properties": {
        "apprentices": [],
        "master": ""
      }
    }
   ```

### Retrieve a single trait <a name="gettrait"></a>

* **URL**

  /traits/:id

* **Method:**

  `GET`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "properties": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

*  **Example**

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/traits/1",
      "createdAt": 1469653760502,
      "updatedAt": 1469654124703,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Trait",
      "description": "A trait which describes Jedi properties",
      "picture": "no picture yet",
      "tags": [
        "jedi",
        "trait",
        "properties"
      ],
      "properties": {
        "apprentices": [],
        "master": ""
      }
    }
   ```

### Update a trait <a name="puttrait"></a>

* **URL**

  /traits/:id

* **Method:**
  
  `PUT`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  ```json
  {
    "$schema": "http://json-schema.org/draft-03/schema",
    "type": "object",
    "required": true,
    "properties": {
      "type": {
        "type": "string",
        "required": true
      },
      "name": {
        "type": "string",
        "required": true
      },
      "description": {
        "type": "string",
        "required": true
      },
      "picture": {
        "type": "string"
      },
      "properties": {
        "type": "object"
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
  ```

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**
  
  * **Code:** 200 <br />

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "required": true,
      "list": {
        "href": {
          "type": "string"
        },
        "createdAt": {
          "type": "date"
        },
        "updatedAt": {
          "type": "date"
        },
        "parent": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "picture": {
          "type": "string"
        },
        "properties": {
          "type": "object"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:**

    ```json
    {
      "$schema": "http://json-schema.org/draft-03/schema",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "reason": {
            "type": "string"
          },
          "locationType": {
            "type": "string"
          },
          "location": {
            "type": "string"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
    ```

*  **Example**

   **Request:**

   ```json
    {
      "name": "Jedi Trait",
      "description": "A trait which describes Jedi properties",
      "picture": "no picture yet",
      "properties": {
        "master": "",
        "apprentices": []
      },
      "tags": [
        "trait",
        "jedi",
        "properties"
      ]
    }
   ```

   **Response:**

   ```json
    {
      "href": "http://localhost:8080/api/traits/1",
      "createdAt": 1469653760502,
      "updatedAt": 1469654124703,
      "parent": "http://localhost:8080/api/games/1",
      "name": "Jedi Trait",
      "description": "A trait which describes Jedi properties",
      "picture": "no picture yet",
      "tags": [
        "jedi",
        "trait",
        "properties"
      ],
      "properties": {
        "apprentices": [],
        "master": ""
      }
    }
   ```

### Delete a trait <a name="deletetrait"></a>

* **URL**

  /traits/:id

* **Method:**
  
  `DELETE`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Authentication:**

  * **Authorization:** ```<app_id>:<org_id>:``` encoded with base64

* **Success Response:**

  * **Code:** 204 NO CONTENT
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED

  OR

  * **Code:** 404 NOT FOUND