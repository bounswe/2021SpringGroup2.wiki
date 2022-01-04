# CMPE 451

## 25.10.2021 - 31.10.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 2 hours  |
| Research on Django | Education | 2 hours |

## 1.11.2021 - 7.11.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 2 hours  |
| Designing app logo on Canva   | Design  | 40 mins  |

## 8.11.2021 - 14.11.2021

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 2 hours  |
| Configure project to be used with PostgreSQL| Implementation| 40 mins  |
| Create User, Post and Eventpost models in Django | Implementation  | 30 mins  |
| Dockerizing backend | Implementation | 1.5 hours  |

### Issues opened

[Issue #161](https://github.com/bounswe/2021SpringGroup2/issues/161)

[Issue #178](https://github.com/bounswe/2021SpringGroup2/issues/178)

### Commits

[Configure project for postgresql and add models for User, Post and EventPost ](https://github.com/bounswe/2021SpringGroup2/commit/76fcd92c418f9fec7e23f5adda2c5c449cb5af64)

[Add requirements.txt](https://github.com/bounswe/2021SpringGroup2/commit/ab7ff75e5aa1684864e406a1a738db20ef925b1a)

[Make database connection details configurable according to being development/production state](https://github.com/bounswe/2021SpringGroup2/commit/a928d825485342b7c8617ed9e3caad96bb0aba46)

[Add dockerfile and docker-compose along with env file for database](https://github.com/bounswe/2021SpringGroup2/commit/8a91abca277d207f14aaea9e7fda531d765ba37d)

### Pull requests

#### Opened

[Dockerize application](https://github.com/bounswe/2021SpringGroup2/pull/180)

#### Merged

[Dockerize application](https://github.com/bounswe/2021SpringGroup2/pull/180)

## 15.11.2021 - 21.11.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 4 hours  |
| Dockerizing backend | Implementation | 1.5 hours  |
| Opening Google Cloud account and start a server | Implementation | 30 mins |
| Debugging problems in deployment | Implementation | 2 hours 30 mins |
| Configuring NGINX server for reverse proxy to serve docker web service | Implementation  | 1 hour |
| Writing individual milestone report | Documentation | 1 hour |
| Contributing to group milestone report by updating sequence diagrams and adding personal summary | Documentation | 30 mins |
| Open and merge some pull requests | Implementation | 30 mins |

### Issues opened

### Commits

[Add migrations to Dockerfile and env file containing database credentials to backend service](https://github.com/bounswe/2021SpringGroup2/commit/ba04beb1a19c6443f2e25f4bb90ca25da6a43a5e)

[Fix migration command on Dockerfile, make debug=True and run webserver without gunicorn temporarily to run backend properly](https://github.com/bounswe/2021SpringGroup2/commit/625a8b46d1e32193ba93f3055bbdf1c650241ffe)

[Update requirements.txt for properly running jwt system](https://github.com/bounswe/2021SpringGroup2/commit/6b1d3c4786eda9f3c3a75dc2882bdd61bf71bbad)

[Add email credentials to docker-compose for now](https://github.com/bounswe/2021SpringGroup2/commit/25e81713511191dda9390659e8b5a71679d85e90)

### Issues involved

[Remote deployment of backend](https://github.com/bounswe/2021SpringGroup2/issues/192)

### Pull requests

#### Opened

[Add migrations to Dockerfile and env file containing database credentials to backend service](https://github.com/bounswe/2021SpringGroup2/pull/185)

[Apply changes in docker to fixed backend code](https://github.com/bounswe/2021SpringGroup2/pull/187)

[Merge cors-related changes to development, remove frontend app and some minor improvements](https://github.com/bounswe/2021SpringGroup2/pull/191)

#### Merged

[Add migrations to Dockerfile and env file containing database credentials to backend service](https://github.com/bounswe/2021SpringGroup2/pull/185)

[Apply changes in docker to fixed backend code](https://github.com/bounswe/2021SpringGroup2/pull/187)

[Merge cors-related changes to development, remove frontend app and some minor improvements](https://github.com/bounswe/2021SpringGroup2/pull/191)


## 22.11.2021 - 28.11.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 2 hours  |


## 29.11.2021 - 06.12.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 2.5 hours  |
| Implementing pagination for event posts  | Implementation  | 1.5 hours  |
| Opening issues and reviewing PR | Documentation | 30 mins |

### Issues opened

[Implement pagination for event posts](https://github.com/bounswe/2021SpringGroup2/issues/207)

### Commits

[Add pagination using REST framework and refactor code](https://github.com/bounswe/2021SpringGroup2/commit/9ca6fa1491fd1bc9088c35e2860dfe4f67cc96b8)


### Pull requests

#### Reviewed and Merged

[Merged the frontend project with the backend project](https://github.com/bounswe/2021SpringGroup2/pull/208)


## 07.12.2021 - 13.12.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 2.5 hours  |
| Updating pagination for new event posts implementation with activity stream | Implementation | 2 hours |
| Adding search functionality | Implementation | 3 hours |
| Writing tests for search functionality | Implementations | 3 hours |
| Configuring Github Workflow | Implementation | 1 hour |
| Opening issues and reviewing some pull requests | Documentation | 30 mins |

### Issues opened

[Add search functionality for event posts](https://github.com/bounswe/2021SpringGroup2/issues/222)

[URLs in controllers should change](https://github.com/bounswe/2021SpringGroup2/issues/221)

[Configure Github Actions to run tests whenever a new commit is pushed to development](https://github.com/bounswe/2021SpringGroup2/issues/232)


### Issues closed

[Implement pagination for event posts](https://github.com/bounswe/2021SpringGroup2/issues/207)

### Commits

[Add pagination using REST framework for the eventposts with activity stream added](https://github.com/bounswe/2021SpringGroup2/commit/000c50645268f400d99f04b51133ea1ac6b62846)

[Fix missing activity stream app and package](https://github.com/bounswe/2021SpringGroup2/commit/bd9eb9ac18f897c678627a1aa19d9a11ad59ebd0)

[Fix minor issues about database](https://github.com/bounswe/2021SpringGroup2/commit/be971aba738722cae9173f8411fb24e0376639df)

[Remove redundant usages of actstream package as requested by PR review](https://github.com/bounswe/2021SpringGroup2/commit/140d35d83370fd29f149c64c838e5c2c209cd7c5)

[Add search functionality for event posts](https://github.com/bounswe/2021SpringGroup2/commit/8cfe65b7ec8179725a50ece0ddce63284546bf21)

[Add unit tests for search functionality](https://github.com/bounswe/2021SpringGroup2/commit/5bb8b57d9c5ad8adbcc4a4228d50d340fb4090d1)

[Add test command and wait_for_db feature to dockerfile](https://github.com/bounswe/2021SpringGroup2/commit/1643a05515cf0f629e4b4112bca2203e50a70227)

[Fix critical datetime bug in eventpost model](https://github.com/bounswe/2021SpringGroup2/commit/f987f824131ce090167e48b8495e8c796448f747)

[Configure Github Actions to run django tests](https://github.com/bounswe/2021SpringGroup2/commit/c902ddf2e11fcf6803f3257e7340a07b62578af5)

[Add quote for python version to prevent YAML parser to parse it as python 3.1](https://github.com/bounswe/2021SpringGroup2/commit/a7037d5c9b8c430e452f8ce9788c287215da8239)

[Fix requirements.txt path](https://github.com/bounswe/2021SpringGroup2/commit/7eb8fe024db73b3413ec08c263cfefa0347bd4d9)

[Add makemigrations to workflow](https://github.com/bounswe/2021SpringGroup2/commit/36a6ddc150c0d4bb0d5f835fa24c947c270aa39b)

[Set env variable to use django tests with pytest](https://github.com/bounswe/2021SpringGroup2/commit/66f25a018ff7a6e585c9b16e0bb41c75b6bbd484)

[Set env variable just after installing pytest](https://github.com/bounswe/2021SpringGroup2/commit/d3e3901085a1b5e50276d1cb668b345b3352067c)

[Remove additional single quotes from echo command](https://github.com/bounswe/2021SpringGroup2/commit/4a22086aaf2b9758b626a6e3ebedaa71fe11735a)

[Fix name of the settings module](https://github.com/bounswe/2021SpringGroup2/commit/9c08e6f9e53930b7b236a61a7c142b181feb3c50)

[Add pytest.ini instead of setting module with env variable](https://github.com/bounswe/2021SpringGroup2/commit/e1e6ebdb58558c6215c4cca3b5bb1341fa627f50)

[Add development branch to push triggers](https://github.com/bounswe/2021SpringGroup2/commit/e1e6ebdb58558c6215c4cca3b5bb1341fa627f50)

[ Add development branch to pull request triggers](https://github.com/bounswe/2021SpringGroup2/commit/3fc942363c07c7bdf2d442a8ebe3f077da56fd37)

[Fix typo about pull_request trigger](https://github.com/bounswe/2021SpringGroup2/commit/5a5e41613b50fb81c0092b6e648a47dd78f0c9e5)




### Pull requests

#### Opened

[Add pagination to event posts](https://github.com/bounswe/2021SpringGroup2/pull/220)

[Add eventpost functionality](https://github.com/bounswe/2021SpringGroup2/pull/231)

[Configure GH Actions for running tests before merging into development branch](https://github.com/bounswe/2021SpringGroup2/pull/237)


#### Reviewed

[Events with activitystream (resolves #213)](https://github.com/bounswe/2021SpringGroup2/pull/218)



## 14.12.2021 - 20.12.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 2 hours  |
| Writing individual group report | Documentation | 1 hour |
| Contributing to Group Milestone report | Documentation| 30 minutes |


### Issues opened


### Issues closed

[Configure Github Actions to run tests whenever a new commit is pushed to development](https://github.com/bounswe/2021SpringGroup2/issues/232)

[Add search functionality for event posts](https://github.com/bounswe/2021SpringGroup2/issues/222)

### Commits


### Pull requests

#### Opened


#### Reviewed


##  20.12.2021 - 27.12.2021
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 2 hours  |
| Writing API documentation for event application | Implementation |  20 mins |
| Implementing event application feature | Implementation | 4 hours |
| Adding unit tests and testing event application feature | Implementation | 2 hours |
| Deployment | Implementation | 30 mins |

### Issues opened

[Implementing event application functionality](https://github.com/bounswe/2021SpringGroup2/issues/275)


### Issues closed


### Commits

[Implement event application functionality](https://github.com/bounswe/2021SpringGroup2/commit/1ccbd9f7c7d799fd19d559a38a44b424284bf2f9)

[Add tests for event application](https://github.com/bounswe/2021SpringGroup2/commit/0143b42caa86e8d9240cab5b6ea0cc5c5308f2de)

### Pull requests

#### Opened

[Applying to event functionality](https://github.com/bounswe/2021SpringGroup2/pull/276)

#### Merged

[Applying to event functionality](https://github.com/bounswe/2021SpringGroup2/pull/276)

#### Reviewed


##  27.12.2021 - 04.01.2022
| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 2 hours  |
| Updating Dockerfile | Implementation | 20 mins |

### Issues opened

[Update Dockerfile for recent changes](https://github.com/bounswe/2021SpringGroup2/issues/302)


### Issues closed


### Commits

[Update Dockerfile for migrations of recently added apps](https://github.com/bounswe/2021SpringGroup2/commit/41a35b142c32273d4374eefc9dc6f37127af3fda)

[Update backend/equipmentposts/views.py](https://github.com/bounswe/2021SpringGroup2/pull/292/commits/4b52a92fbb869402dc606352c48a5600d22e284e)

[Update backend/equipmentposts/views.py](https://github.com/bounswe/2021SpringGroup2/pull/292/commits/38080478b452583c8ce316af4c59b4c0c4a65ac2)

[Update backend/equipmentposts/views.py](https://github.com/bounswe/2021SpringGroup2/pull/292/commits/06e28515d8ac08800e1bc531f979af86beac21eb)

[Update backend/equipmentposts/views.py](https://github.com/bounswe/2021SpringGroup2/pull/292/commits/9c9d62e5ae44a6068166b03395c55d2708f8d10c)

[Update backend/equipmentposts/views.py](https://github.com/bounswe/2021SpringGroup2/pull/292/commits/707c89e995d1350862dc112fa43c943bed1894ac)

[Update backend/equipmentposts/views.py](https://github.com/bounswe/2021SpringGroup2/pull/292/commits/e4d933653c8e0712bc1531bbc735b8bbc38b6025)

### Pull requests

#### Opened

[Docker update](https://github.com/bounswe/2021SpringGroup2/commit/86139f6fe261291c23033de96d97832e25c0164e)

#### Merged

[Docker update](https://github.com/bounswe/2021SpringGroup2/commit/86139f6fe261291c23033de96d97832e25c0164e)

#### Reviewed

[Equipment posts API (resolves #268)](https://github.com/bounswe/2021SpringGroup2/pull/292)

[Badges API](https://github.com/bounswe/2021SpringGroup2/pull/297)

[Privacy settings](https://github.com/bounswe/2021SpringGroup2/pull/298)

[Comments/answers API](https://github.com/bounswe/2021SpringGroup2/pull/309)


# CMPE 352
## Week 1 (23-30 March 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 2 hours  |
| Research about interesting Github repositories and documenting them   | Research, Documentation  | 45 mins  |
| Creating personal wiki page | Documentation | 15 mins |
| Opening issues and editing some issues | Organization | 10 mins |


## Week 2 (31 March-7 April 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 1 hour 30 mins  |
| Documenting system requirements   | Documentation  | 1 hour 15 mins  |

## Week 3 (7-14 April 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending customer meeting | Meeting | 2 hours |
| Attending group meeting  | Meeting  | 1 hour 30 mins  |

## Week 4 (14-21 April 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 1 hour 30 mins  |
| Documenting scenario #1 | Documentation | 30 mins |
| Review of scenario #1 | Documentation | 1 hour |

## Week 5 (21-28 April 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 2 hours  |
| Working on Post class in class diagram | Documentation | 15 mins |
| Attending TA meeting | Documentation | 1 hour |
| Attending PS | Meeting | 45 mins |
| Creating sequence diagrams for user search and equipment search | Documentation | 1 hour |

## Week 6 (28 April - 5 May 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 2 hours  |
| Adding functionalities related with search to use-case diagram | Documentation | 15 mins |
| Editing class diagram to change names of overloaded functions in search classes and changing userID field in various classes to have correct data type | Documentation | 25 mins |
| Attending TA meeting | Meeting| 1 hour |

## Week 7 (5 - 9 May 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending TA meeting  | Meeting  | 1 hour  |
| Writing summary of my work to Milestone report | Documentation | 25 mins |
| Filling in RAM for my part| Documentation | 15 mins |
| Adding review for Project Libre to Milestone report | Documentation | 10 mins |
| Passing Project Plan for 451 to Project Libre plan | Documentation | 1 hour |

## Week 8 (10 - 17 May 2021)
### **SPRING BREAK**

## Week 9 (17 - 24 May 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting  | Meeting  | 1 hour 30 mins  |
| Opening new issues for practice-app | Documentation | 10 mins |
| Creating general project structure, adding examples for Flask app and unit tests, dockerizing application | Coding | 1 hour 45 mins |

## Week 10 (24 - 31 May 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meetings  | Meeting  | 3 hour 30 mins  |
| Attending PS meeting | Meeting | 1 hour |
| Opening new issues for practice-app and reporting status in active issues | Documentation | 10 mins |
| Writing the API endpoint to get events by ID using covid19 API and GeoNames API | Coding | 2 hours |
| Dockerizing postgresql | Coding | 40 mins |

## Week 11 (31 May - 6 Jun 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending PS meeting | Meeting | 1 hour |
| Fixing docker problems related with database | Coding | 1 hour 30 mins |
| Attending group meetings | Meeting | 2 hours |
| Attending TA meeting | Meeting | 2 hours |
| Changing API endpoint for getting events by ID to use database | Coding | 50 mins |
| Writing API for following a user | Coding | 45 mins |
| Creating `following` database, fixing some errors in table creation code and getting database ready on docker | 2 hours 30 mins |


## Week 12 (6 - 13 Jun 2021)

| Task  | Type | Duration
| ------ | ---- |----|
| Attending group meeting | Meeting | 1 hour |
| Splitting API code to multiple files and managing them in a main file | Coding | 45 mins |
| Fixing some errors in API endpoint for getting event by ID | Coding | 30 mins |
| Fixing some errors in API endpoint for following a user | Coding | 30 mins |
| Reporting my status at issues | Documentation | 10 mins |
| Writing my part in API documentation | Documentation | 10 mins |


