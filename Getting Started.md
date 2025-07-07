# Getting Started

## Deploy your Knownora instance

1. Make sure you have Docker Engine with the Docker-Compose plugin installed on your system. If you don't, use this guide: https://docs.docker.com/engine/install/ and follow the instructions for your OS.

2. Start by cloning the reposity to your server:
    ```
    $ git clone https://github.com/niklasbergercom/knownora
    ```

3. Change into the knownora directory:
    ```
    $ cd knownora
    ```

4. Open the docker-compose.yml file. On Debian-like systems, you can use Nano:
    ```
    $ nano docker-compose.yml
    ```
    Replace `CHANGEME-DBPASS` with a secure password for the MariaDB database Knownora will be using. You should keep it somewhere save: You'll need it if you want to access, backup or restore your database.

    If port 80 is already in use by another application, change `80:8080` under the `frontend` container to another value of your choice, for example `8081:8080` if you want your instance to be accessible under port 8081.

    After you've made your changes, exit Nano by pressing `CTRL` + `X`, then `Y`, then `Enter`.

5. Start the Docker stack:
    ```
    $ docker compose up -d
    ```