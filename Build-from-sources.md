## Environment

### Build environment

Prerequisites:
- 3 Github accounts
- one of the github accounts should be authorized in [travis](https://travis-ci.org)
- the same github account should be authorized in [codacy](https://codacy.com)

| Variable | Description |
|---|---|
| GITHUB_USER1_NAME | First account github nickname. |
| GITHUB_USER1_TOKEN | First account github access token. |
| TRAVIS_USER1_TOKEN | First account travis access token. |
| CODACY_USER1_TOKEN | First account codacy access token. |
| GITHUB_USER2_TOKEN | Second account github access token. |
| GITHUB_USER3_TOKEN | Third account github access token. |

Hints:
- Github access tokens should have `repo`, `delete_repo` scopes. It can be generated in [github settings](https://github.com/settings/tokens).
- Travis access token could be retrieved from travis cli or it can be found in [travis profile](https://travis-ci.org/profile).
- Codacy access token could be generated in [codacy account settings](https://app.codacy.com/account/apiTokens).

### Production environment

Prerequisites:
- Github OAuth App
- [node.js + npm](https://nodejs.org/en/download/) installed
- [ruby](https://www.ruby-lang.org/en/documentation/installation/) installed
- [travis cli client](https://github.com/travis-ci/travis.rb#installation) installed
- python installed
 
| Variable | Description |
|---|---|
| REST_URL | Outer flaxo REST api endpoint. F.e. `http://localhost:8080/rest`. |
| GITHUB_ID | Github OAuth App id. |
| GITHUB_SECRET | Github OAuth App secret. |
| MOSS_USER_ID | Moss system userid. |
| POSTGRES_USER | PostgreSQL user name. |
| POSTGRES_PASSWORD | PostgreSQL user password. |
| POSTGRES_DB | PostgreSQL database name. |
| data_dir | PostgreSQL database mount path. |

Hints:
- Github OAuth app can be created in [github developer settings](https://github.com/settings/developers).
- Moss user id can be received through [mailing registration](https://theory.stanford.edu/~aiken/moss/).
- Flaxo database runs in a container. This way `data_dir` is used to store database files in the host machine's directory rather then in a container's one.

## Building and testing

To build the app and run all tests with preconfigured build environment.

```bash
./gradlew build
```

## Getting everything up and running

After the production environment is preconfigured then all flaxo services can be launched one by one.

To run production database at 5433 port.
```bash
cd docker/docker-compose
docker-compose run -p 5433:5432 postgres
```

To run data2graph at 8088 port.
```bash
cd docker/docker-compose
docker-compose up data2graph
```

To run backend.
```bash
./gradlew bootRun
```

To run frontend at 8088 port [http://localhost:8088](http://localhost:8088).
```bash
./gradlew runFrontend
```