<div id="top-header" style="with:100%;height:auto;text-align:right;">
    <img src="./docs/images/pr-banner-long.png">
</div>

# INFRASTRUCTURE PLATFORMS

[![Generic badge](https://shields.io/badge/version-2.0-blue.svg)](https://shields.io/)
[![Open Source? Yes!](https://badgen.net/badge/Open%20Source%20%3F/Yes%21/blue?icon=github)](./)
[![MIT license](https://shields.io/badge/License-MIT-blue.svg)](./LICENSE)
<br><br>

# NGINX + PHP 5.6/7+

- [./main](../../README.md)
- [Features](#features)
- [Service Configuration](#configuration)
- [Platform Service Management](#management)
- [Use this platform for your own projects](#platform-integration)
<br>

> [!CAUTION]
> **SECURITY NOTICE:** PHP versions on this repository are unsupported and exposed to unpatched security vulnerabilities.
>
> This repository offers **PHP versions from 5.6 to 7.4**, which all of them have reached End of Life (EOL) and no longer receives security updates.
> - **Do not use this setup in production.**
> - Use this repository strictly for **case studies, local testing, and refactoring legacy PHP codebases**.
> - For active, secure PHP releases, always follow the [Official PHP Supported Versions](https://www.php.net/supported-versions.php).
>

> [!IMPORTANT]
> - **Modular architecture:** This repository acts as part of a central hub designed to gather and orchestrate multiple standalone platform repositories. Visit [Platforms Docker / Podman Boilerplate](https://github.com/pabloripoll/platforms-docker-podman-boilerplate).
> - **Placeholder scripts:** Some included scripts are for example purposes only until the individual platform repositories finalize their shipping and integration workflows.
> - **Intended scope:** Use this repository strictly for **case studies, local testing, and refactoring legacy PHP codebases**.
>

## <a id="features"></a>Features

![Alpine Linux](https://shields.io/badge/Alpine_Linux-%230D597F.svg?style=for-the-badge&logo=alpine-linux&logoColor=white)
![Debian](https://shields.io/badge/debian-red?style=for-the-badge&logo=debian&logoColor=orange&color=darkred)
![Nginx](https://shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![PHP](https://shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Composer](https://shields.io/badge/Composer-777BB4?style=for-the-badge&logo=composer&logoColor=white)

**Platform Integration**:
- [Platform Documentation](./docs/Integration.md)

Content:
- Linux Alpine
- PHP FPM
    - https://hub.docker.com/layers/library/php/5.6-fpm-alpine
    - https://hub.docker.com/layers/library/php/7.0-fpm-alpine
    - https://hub.docker.com/layers/library/php/7.1-fpm-alpine
    - https://hub.docker.com/layers/library/php/7.2-fpm-alpine
    - https://hub.docker.com/layers/library/php/7.3-fpm-alpine
    - https://hub.docker.com/layers/library/php/7.4-fpm-alpine
- PHP Composer
<br><br>

It can be installed the most known **PHP** frameworks:

![Symfony](https://shields.io/badge/Symfony-000000?style=for-the-badge&logo=Symfony&logoColor=white)
![Laravel](https://shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Codeigniter](https://shields.io/badge/Codeigniter-EF4223?style=for-the-badge&logo=codeigniter&logoColor=white)
![Yii](https://shields.io/badge/Yii%20Framework-282828?style=for-the-badge&logo=yii&logoColor=40B3D8)
![Wordpress](https://shields.io/badge/Wordpress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Joomla](https://shields.io/badge/Joomla-5091CD?style=for-the-badge&logo=joomla&logoColor=white)

- [Symfony](https://symfony.com/)
- [Laravel](https://laravel.com/)
- [Zend](https://framework.zend.com/)
- [Codeigniter](https://codeigniter.es/)
- [Phalcon](https://phalcon.io/es-es)
- [CakePHP](https://cakephp.org/)
- [Yii](https://www.yiiframework.com/)
- Others...
<br>

Take into account that each framework will demand its specific configuration from inside container.
<br><br>

## <a id="configuration"></a>Service Configuration

There is a dedicated GNU Makefile script the root of this repository with recipes that focus on specific terminal commands required to manage the container.

This service platform is designed to be managed by a parent `./../../.env` and `./../../Makefile` but at the end, it feeds this `./container/.env` and it can be edited manually if no GNU Makefile script is in used. If it is such the case, create a copy from the example `./container/.env.example` into `./container/.env`.

The service container whether the engine is Docker or Podman, depends on the `./container/docker-compose.yml`.

Required environment variables at `./container/.env` *(all values are customizable)*:
```sh
COMPOSE_LEAD=myproj                                 # <- lead abbreviation or acronym as part of related containers naming rule -------------------------> #
COMPOSE_SLUG=dev                                    # <- instance/branch identifier (e.g., dev_a, dev_b) as part of the related containers naming rule --> #
COMPOSE_CNET=$(COMPOSE_LEAD)-net-$(COMPOSE_SLUG)    # <- useful for networking to connect between containers --------------------------------------------> #
COMPOSE_IMGK=alpine-3.15-nginx-php-7                # <- real main image keys to manage automations for sharing resources -------------------------------> #
COMPOSE_CAAS=$(COMPOSE_LEAD)-api-$(COMPOSE_SLUG)    # <- container name to build container as a service - container name --------------------------------> #
COMPOSE_HOST=127.0.0.1                              # <- machine hostname referrer - not necessary for this project -------------------------------------> #
COMPOSE_PORT=7501                                   # <- local machine port opened for container service ------------------------------------------------> #
COMPOSE_BIND="../../../api-rest"                    # <- path where application is binded from container to local ---------------------------------------> #
COMPOSE_CPUS=2.00                                   # <- container's maximum CPUs usage to apply by docker-compose - leave it empty for full usage ------> #
COMPOSE_MEMO=128M                                   # <- container's maximum CPUs usage to apply by docker-compose - leave it empty for full usage ------> #
COMPOSE_SWAP=256M                                   # <- container's maximum RAM usage to apply by docker-compose ---------------------------------------> #
COMPOSE_USER=osuser                                 # <- container's project directory user -------------------------------------------------------------> #
COMPOSE_GROUP=osgroup                               # <- container's project directory group ------------------------------------------------------------> #
```

<font color="orange"><b>IMPORTANT:</b></font>

Although the project aims to keep platform settings consistent across machines, some runtime requirements can differ between environments *(for example: memory limits or which supervisord services should be active)*.

> Note: Though this platform aim is for REST API services, it also can be used for monolith web applications

### Containers Access Modes

This service container is designed to bind container working directory with local machine - see: [Use this platform for your own projects](#platform-integration)

- If no application is on `/services/api-rest` directory *(or your custom binded directory name)* once container is up it wont provide a application and therefore NGINX will respond with an error. Copy an start-up example application or create a parking page.
- Set the required environment values in `./container/.env` from `./container/.env.example` if no GNU Make will be applied.
- Set the required configuration files by coping and updating them depending on your project requirements.
- Container availability by building the container with `docker-compose.yml` in separated configuration layers
    - Stand-alone
        - The container is intended to be published directly and accessed from the host network, typically via `0.0.0.0:<port>`. It does not require a shared Docker network. It is a common setting for local development.
    - Inside a Custom Network
        - The container is attached to a custom Docker network and is intended to be accessed through a reverse proxy or other containers on the same network.
        - This network setting is useful for isolating services while still allowing container-to-container communication.
        - It is a strongly recommended setting for remote deployment to avoid exposing the localhost port in used and protect by firewall.
        - <b>Connect from one container to another inside the custom network, by container name and its own exposed port</b>.
    - Host-Gateway
        - The container can reach services running on the host machine using the Docker host gateway mapping. This is useful when the container must access local services on the VPS/host, while public access is still handled through a reverse proxy. It is a recommended setting for remote deployment too.
    - Public exposure is controlled by the `ports` mapping.
    - `0.0.0.0:<port>` means externally accessible.
    - `127.0.0.1:<port>` means local-only access on the host and requires a reverse proxy, e.g. NGINX.
    - Docker network attachment controls container-to-container communication.
    - Host-gateway controls container-to-host communication.
<br><br>

### Dockerfile

You might be using this repository with different databases connection. Copy from sample and set the correct packages and modules required by commenting them out, and others not required is recommended to be commented. In this way, the container will be built only with the neccessary settings an in less time

- `./container/Dockerfile-Alpine-PHP-72` -> `./container/Dockerfile`

Optionally, the platform directory could come with a Dockerfile with Debian version in case of AI preference usage.

### NGINX

The default example is a server block for a REST API, but it can be use for webapps too

- `./container/config/nginx/conf.d-sample/default.conf` -> `./container/config/nginx/conf.d/default.conf`

### PHP

These are the default PHP settings. Copy them all with the proper configuration required for your project

- `./container/config/nginx/conf.d-sample/fpm-pool.conf` -> `./container/config/nginx/conf.d/fpm-pool.conf`
- `./container/config/php/conf.d-sample/php.ini` -> `./container/config/php/conf.d/php.ini`

```bash
# Memory limit
memory_limit = 128M # must be equal or less than container max memory usage
```

To automatically run the PHP application, create the Supervisord service that runs the application. You can choose the dev or production version, and set it according to your project requirements

- `./container/config/supervisor/conf.d-sample/php-fpm.conf` -> `./container/config/supervisor/conf.d/php-fpm.conf`

```bash
[program:php-fpm]
command=php-fpm7 -F
stdout_logfile=/dev/stdout
stdout_logfile_maxbytes=0
stderr_logfile=/dev/stderr
stderr_logfile_maxbytes=0
autostart=true
autorestart=true
startretries=0
```
**For PHP 5.6 the command must be:** `command=php-fpm -F`
<br>

To support environment-specific differences, there is a sample supervisor configuration directory:
`./platforms/nginx-php-7/container/config/supervisor/conf.d-sample`

Before building the container you must copy that directory to:
`./platforms/nginx-php-7/container/config/supervisor/conf.d`

Make sure the copied conf.d contains at least the service files needed to run Nginx and PHP-FPM (for example, supervisor program entries for nginx and php-fpm).

```bash
$ cd ./platforms/nginx-php-7/container/config/supervisor
$ cp -vn conf.d-sample/nginx.conf conf.d-sample/php-fpm.conf conf.d/
'conf.d-sample/nginx.conf' -> 'conf.d/nginx.conf'
'conf.d-sample/php-fpm.conf' -> 'conf.d/php-fpm.conf'
```

This approach lets developers run additional worker processes locally without changing the shared platform settings. If you need to update Nginx, PHP, or supervisord configurations on a running container, there are Makefile recipes in `./platforms/nginx-php-7/Makefile` that can apply changes *(reload or update services)* without destroying and rebuilding the container. Check the Makefile for available targets and usage by executing `$ make help` in its directory.

### Crucial Updates for Legacy Version Matching on Dockerfile

If you decide to uncomment and use the secondary options later, please notice that I explicitly targeted historical versions in the PECL blocks. Modern versions of these packages will fail to build on PHP 5.6:

- MongoDB: Pinned to mongodb-1.7.5 (The last series to support PHP 5.6).
- Redis: Pinned to redis-4.3.0 (The final legacy support version).
- AMQP: Pinned to amqp-1.11.0.
- XDebug: Pinned to xdebug-2.5.5 (XDebug 3+ requires PHP 7.2+).

If you plan to use PostgreSQL, keep in mind you will need to add postgresql-dev to your apk add list first so the compiler can find the database headers.
<br><br>


## <a id="management"></a>Platform Service Management

To manage the container, run the GNU Make recipes
```bash
$ make help
Usage: $ make [target]
Targets:
$ make help                           shows this Makefile help message
$ make hostcheck                      shows this project port availability on local machine
$ make env-set                        sets docker .env file
$ make info                           shows container information
$ make ssh                            enters the container shell
$ make up                             starts and recreates containers if compose config or image changed, runnning in detached mode
$ make build                          builds and ensures changes in the Dockerfile, build steps, or copied-in files are applied. Not --no-recreate
$ make network                        starts up into an existing custom network for container-to-container communication, runnning in detached mode
$ make host-gateway                   starts up for container-to-host communication, runnning in detached mode
$ make start                          starts the container and put on running from latest configuration
$ make stop                           stops the running container but data will not be destroyed
$ make restart                        restarts the running container
$ make clear                          removes container from Docker running containers
$ make destroy                        delete container image from Docker cache
$ make dev                            sets a development enviroment
$ make supervisord-conf               lists supervisord services set on the running container
$ make supervisord-update             updates supervisord services without the need of stoping or rebuilding the container
$ make nginx-conf                     shows nginx configuration set on the running container
$ make nginx-update                   updates nginx configuration without the need of stoping or rebuilding the container
$ make nginx-default-conf             shows nginx default server block set on the running container
$ make nginx-default-update           updates nginx default server block without the need of stoping or rebuilding the container
$ make php-conf                       shows php configuration set on the running container
$ make php-conf-update                updates php configuration without the need of stoping or rebuilding the container
$ make php-fpm-conf                   shows PHP-FPM configuration set on the running container
$ make php-fpm-update                 updates PHP-FPM configuration without the need of stoping or rebuilding the container
```
<br>


## <a id="platform-integration"></a>Use this platform for your own projects

The following directories structure is the suggested design to integrate this platform into your project's stack. Remember to follow the [the integration documentation](./docs/Integration.md) to adapt this infrastructure platforms design to your projects.
```sh
.
├── platforms/                              # infrastructure platforms
│   │
│   ├── nginx-php-7/                        # cloned platform
│   │   ├── container/
│   │   │   ├── config
│   │   │   ├── .env
│   │   │   ├── docker-compose.yml
│   │   │   └── Dockerfile
│   │   └── Makefile
│   │
│   └── ...{other-platform}/                # include other platforms if needed
│
├── resources
│   ├── automation/
│   │   ├── local/
│   │   │   ├── Makefile.child              # this goes inside ./services/[service-directory]
│   │   │   ├── Makefile                    # this is the main makefile for unix like systems that goes in the root of this repository
│   │   │   └── Makefile.Windows            # this is the main makefile windows systems that goes in the root of this repository
│   │   └── remote/                         # this directory is intended for store remote instance makefile, bash scripts, etc.
│   │       └── ...
│   └── docs/                               # orientative documentation
│       └── ...
│
├── services/                               # active services respositories
│   ├── api-rest/
│   │   ├── src/
│   │   ├── .env
│   │   ├── vendor/
│   │   └── etc...
│   └── api-rest-ai/                        # AI Agent assistance specialized directory
│       ├── .cursorrules                    # System instructions for Cursor IDE
│       ├── .github/
│       │   └── copilot-instructions.md     # System instructions for GitHub Copilot
│       ├── mcp-configs/                    # Model Context Protocol schemas
│       │   ├── postgres-mcp.json           # Bridge to inspect database schemas directly
│       │   └── filesystem-mcp.json         # Scope rules for directory restrictions
│       └── prompts/                        # Shared templates for onboarding tasks
│           ├── 01-add-api-endpoint.md
│           ├── 02-db-migration.md
│           └── 03-generate-unit-test.md
│
├── .env
├── Makefile
└── README.md
```

- **Instead of build the structure manually, you can clone [PLATFORMS DOCKER / PODMAN BOILERPLATE](https://github.com/pabloripoll/platforms-docker-podman-boilerplate) repository.**

### Files in `./docs` directory

There you will find the `./docs/integration/resources/` automation helpers and in `./docs/integration/root/` the main files required for your infrastructure platforms project.
<br>

### Using this platform as Submodule vs Detached Repository

- Create the above directories or clone from repository the suggested directories structure to integrate this platform for your business code.

- Execute this command:
```bash
$ git clone https://github.com/pabloripoll/platforms-docker-podman-nginx-php-7 ./platforms/nginx-php-7
```

- Go back to the root of the project and choose between Git **submodule** or **detached repository** approaches:

#### 1. GIT Detached Repository *(Recommended)*

> In this method, Git commands can be executed **whether from inside the container or on the local machine**.

- Remove `./platforms` from local and git cache:
  ```bash
  $ git rm -r --cached -- "platforms/*" ":(exclude)platforms/.gitkeep"
  $ git clean -fd
  $ git reset --hard
  $ git commit -m "maint: service api-rest directory and its default installation removed"
  ```

- Clone the desired repository as a detached repository:
  ```bash
  $ git clone git@[vcs]:[account]/[repository].git ./platforms
  ```

- The `./platforms/nginx-php-7` directory is now an **independent repository**, not tracked as a submodule in your main repo. From now on, you will be able to use git commands freely inside the `./platforms/nginx-php-7` directory.
<br>

#### 2. GIT Sub-module

> In this method, Git commands can be executed **only from inside the container**.

- Remove `./platforms` from local and git cache:
  ```bash
  $ rm -rfv ./platforms/* ./platforms/.[!.]*$
  $ git rm -r --cached apirest
  $ git commit -m "maint: apirest directory and its default installation removed"
  ```

- Add the desired repository as a submodule:
  ```bash
  $ git submodule add git@[vcs]:[account]/[repository].git ./platforms
  $ git commit -m "maint: apirest as a git submodule added"
  ```

- To update submodule contents:
  ```bash
  $ cd ./platforms/nginx-php-7
  $ git pull origin main  # or desired branch
  ```

- To initialize or update submodules after `git clone`:
  ```bash
  $ git submodule update --init --recursive
  ```

#### Summary Table

| Approach         | Repo independence | Where to run git commands | Use case                         |
|------------------|-------------------|---------------------------|----------------------------------|
| Submodule        | Tracked by main   | Inside container          | Main repo controls webapp version|
| Detached (rec.)  | Fully independent | Local or container        | Maximum flexibility              |

> **Note**: After new project cloned inside `./platforms`, consider adding `./platforms/.gitkeep` in it to prevent accidental tracking *(especially for detached repository)*.

<br>

## Contributing

Contributions are very welcome! Please open issues or submit PRs for improvements, new features, or bug fixes.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -am 'feat: Add new feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Create a new Pull Request
<br><br>


## License

This project is open-sourced under the [MIT license](LICENSE).

<!-- FOOTER -->
<br>

---

<br>

- [GO TOP ⮙](#top-header)

<div style="with:100%;height:auto;text-align:right;">
    <img src="./docs/images/pr-banner-long.png">
</div>