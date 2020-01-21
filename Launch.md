# How to run the application

1. Register in [Moss](http://moss.stanford.edu) and find the id in the received email.
2. Download the [docker-compose file](https://raw.githubusercontent.com/gitplag/gitplag/master/docker/docker-compose.yml) and the [.env file](https://raw.githubusercontent.com/gitplag/gitplag/master/docker/.env) to your machine and place them in one directory.
3. Specify parameter values in the .env file. Bold ones are mandatory:

| Parameter        | Value           |
| ------------- |-------------|
|**POSTGRES_DB**|Name of the database (i.e. _gitplag_)|
|**POSTGRES_USER**|Database username|
|**POSTGRES_PASSWORD**|Database password|
|**gitplag_directory**|Application data directory|
|**ui_port**|Port of the user interface|
|**gitplag_version**|Versions of gitplag images are [here](https://hub.docker.com/r/nikstep/gitplag/tags)|
|**flaxo_version**|Versions of [data2graph](https://github.com/tcibinan/data2graph) images are [here](https://hub.docker.com/r/flaxo/data2graph/tags)|
|server_url|URL address of the server. Default is http://localhost|
|GITPLAG_GITHUB_AUTH|Github authentication header|
|GITPLAG_GITLAB_AUTH|Gitlab authentication header|
|GITPLAG_BITBUCKET_AUTH|Bitbucket authentication header|

Set the authentication header if you want to use private repositories. For Github, obtain a token with access to repo [here](https://github.com/settings/tokens/new) and set the Github variable as `token <token>`.

4. Run the following command:
`docker-compose up`
5. Open localhost:_ui_port_