# Build from sources

To build the app and run all tests.

```bash
./gradlew build
```

To run backend.
```bash
./gradlew bootRun
```

To run frontend at 8088 port [http://localhost:8088](http://localhost:8088).
```bash
./gradlew runFrontend
```

## Environment

Everything described below was developed and tested only on linux-based systems 
and may not work at all on windows.

*All options which are not required are used only in integration tests.*

Prerequisites:
- Github OAuth App - **required**
- [node.js + npm](https://nodejs.org/en/download/) installed - **required**
- [ruby](https://www.ruby-lang.org/en/documentation/installation/) installed - **required**
- [travis cli client](https://github.com/travis-ci/travis.rb#installation) installed - **required**
- 3 Github accounts
- One of github accounts should be authorized in [travis](https://travis-ci.org)
- The same github account should be authorized in [codacy](https://codacy.com)

### Environment variables

To run the application and integration tests you should set several system variables.
 
| Variable | Description |
|---|---|
| REST_URL | **required**. Outer rest url. |
| GITHUB_ID | **required**. Github OAuth App id. |
| GITHUB_SECRET | **required**. Github OAuth App secret. |
| GITHUB_WEB_HOOK_URL | **required**. Github web hook redirect url `REST_URL/github/hook`. |
| TRAVIS_WEB_HOOK_URL | **required**. Travis web hook redirect url `REST_URL/travis/hook`. |
| MOSS_USER_ID | **required**. Moss system userid. |
| GITHUB_USER1_NAME | First account github nickname. |
| GITHUB_USER1_TOKEN | First account github access token. |
| TRAVIS_USER1_TOKEN | First account travis access token. |
| CODACY_USER1_TOKEN | First account codacy access token. |
| GITHUB_USER2_TOKEN | Second account github access token. |
| GITHUB_USER3_TOKEN | Third account github access token. |

Hints:

- Github id and secret are parameters of your Github OAuth App.
- Github access tokens should have `repo`, `delete_repo` scopes. It can be generated in [github account developer settings](https://github.com/settings/tokens).
- Travis access token could be retrieved from travis cli or it can be found in [travis profile](https://travis-ci.org/profile).
- Codacy access token could be generated in [codacy account settings](https://app.codacy.com/account/apiTokens).
- Moss user id can be received through mailing registration or it can be found in several github gists.

### Frontend temporary configuration

Currently, `frontend/src/main/kotlin/org/flaxo/frontend/Configuration.kt` should be
configured manually.

```kotlin
object Configuration {
    const val SERVER_URL = "http://actual/rest/url"
}
```

### npm

Node.js npm should be installed to build flaxo's frontend.

### Travis integration

Currently travis platform doesn't have oauth procedure enabled 
and the only way to retrieve travis access token is to get it from the travis cli client. 
Flaxo now uses this client and it is necessary to have [ruby](https://www.ruby-lang.org/en/documentation/installation/) 
and [travis cli client](https://github.com/travis-ci/travis.rb#installation) installed on the machine.

On unix systems installation could look like the following.
```bash
sudo apt-get install ruby-full gcc libffi-dev make
gem install travis -v 1.8.8 --no-rdoc --no-ri
```

To ensure the installation's finished successfully, type `travis` in a terminal 
and a list of possible travis cli commands should be listed.