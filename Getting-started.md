To deploy flaxo application in your environment you can use the following approach:

1. Create Github OAuth App and collect its `id` and `secret`.
2. Install `docker` and `docker-compose` tools.
3. Clone flaxo repository.
4. Configure several environment variables in the following repository file `docker/compose/.env`.

| Variable | Description |
|---|---|
| REST_URL | Flaxo external rest endpoint which will be used by flaxo frontend and some integrated external services. F.e. `http://localhost:8080/rest`.|
| GITHUB_ID | Your Github OAuth App id. |
| GITHUB_SECRET | Your Github OAuth App secret. |
| GITHUB_WEB_HOOK_URL | Flaxo github webhook url which will be used by github. It is `$REST_URL`/github/hook. |
| TRAVIS_WEB_HOOK_URL | Flaxo travis webhook url which will be used by travis. It is `$REST_URL`/travis/hook. |
| MOSS_USER_ID | Moss system user id that can be retrieved using email registration process. More info can be found [here](https://theory.stanford.edu/~aiken/moss/).|
| POSTGRES_USER | PostgreSQL user name. |
| POSTGRES_PASSWORD | PostgreSQL user password. |
| POSTGRES_DB | PostgreSQL database name. |
| tag | Flaxo release to launch. |
| data_dir | Database files directory path. |
| logs_dir | Flaxo logs directory path. |

If you have `docker` and `docker-compose` installed then you can follow the list of the commands below. Notice that you should replace all parameters `${...}` with actual values. The latest flaxo release `${FLAXO_RELEASE}` can be found [here](https://github.com/tcibinan/flaxo/releases).

```
export tag=${FLAXO_RELEASE}
git clone https://github.com/tcibinan/flaxo.git
cd flaxo
git checkout tags/$tag

cd docker/compose
echo "REST_URL=${REST_URL}" >> .env
echo "GITHUB_ID=${GITHUB_ID}" >> .env
echo "GITHUB_SECRET=${GITHUB_SECRET}" >> .env
echo "GITHUB_WEB_HOOK_URL=${GITHUB_WEB_HOOK_URL}" >> .env
echo "TRAVIS_WEB_HOOK_URL=${TRAVIS_WEB_HOOK_URL}" >> .env
echo "MOSS_USER_ID=${MOSS_USER_ID}" >> .env
echo "POSTGRES_USER=${POSTGRES_USER}" >> .env
echo "POSTGRES_PASSWORD=${POSTGRES_PASSWORD}" >> .env
echo "POSTGRES_DB=${POSTGRES_DB}" >> .env
echo "tag=${tag}" >> .env
echo "data_dir=${data_dir}" >> .env
echo "logs_dir=${logs_dir}" >> .env
docker-compose up
```