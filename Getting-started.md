To deploy flaxo application in your environment you can use the following approach:

1. Create Github OAuth App and collect its `id` and `secret`.
2. Retrieve MOSS `userid` following the instructions from [the official site](https://theory.stanford.edu/~aiken/moss/).
2. Install `docker` and `docker-compose` tools.
3. Clone flaxo repository.
4. Configure several environment variables in the following repository file `docker/compose/.env`.

| Variable | Description |
|---|---|
| REST_URL | Flaxo external rest endpoint which will be used by flaxo frontend and some integrated external services. F.e. `http://localhost:8080/rest`.|
| GITHUB_ID | Your Github OAuth App id. |
| GITHUB_SECRET | Your Github OAuth App secret. |
| MOSS_USER_ID | Moss system user id that can be retrieved using email registration process. More info can be found [here](https://theory.stanford.edu/~aiken/moss/).|
| POSTGRES_USER | PostgreSQL user name. |
| POSTGRES_PASSWORD | PostgreSQL user password. |
| POSTGRES_DB | PostgreSQL database name. |
| tag | Flaxo release to launch. The latest flaxo release can be found [here](https://github.com/tcibinan/flaxo/releases) and it should be specified without `v` prefix. |
| data2graph_tag | data2graph release to launch. The latest data2graph release can be found [here](https://github.com/tcibinan/data2graph/releases) and it should be specified without `v` prefix. |
| data_dir | Database files directory path. |
| logs_dir | Flaxo logs directory path. |

You can follow the list of the commands below to deploy the app. 

```
export tag=0.1.10
git clone https://github.com/tcibinan/flaxo.git
cd flaxo
git checkout v$tag

cd docker/compose
docker-compose up
```