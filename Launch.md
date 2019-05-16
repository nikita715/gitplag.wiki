# How to run the application

1. Register in [Moss](http://moss.stanford.edu) and find id in the received email.
2. Download the [docker-compose](https://github.com/nikita715/gitplag/blob/master/docker/docker-compose.yml) file and the [.env](https://github.com/nikita715/gitplag/blob/master/docker/.env) file to your machine and place them in one directory.
3. Specify parameter values in the .env file:

| Parameter        | Value           |
| ------------- |-------------|
|**POSTGRES_DB**|Name of the database|
|**POSTGRES_USER**|Database username|
|**POSTGRES_PASSWORD**|Database password|
|**gitplag_directory**|Application data directory|
|**ui_port**|Port of the user interface|
|server_url|URL address of the server. Default is http://localhost|
|GITPLAG_GITHUB_AUTH|Github authentication header|
|GITPLAG_GITLAB_AUTH|Gitlab authentication header|
|GITPLAG_BITBUCKET_AUTH|Bitbucket authentication header|

4. Run the following command:
`docker-compose up`