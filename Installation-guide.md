Installation is available via `Docker file` and `Local software`

## Docker file

### Prerequisites:
* CURL
* Docker
* Docker Compose

### Guide
* Clone the project
* Ask `.env.development` key from team member
* Ask `.env.key` key from team member
* Ask `development.key` file and put it to `config/credentials`
* Ask `test.key` file and put it to `config/credentials`
* Run `docker-compose up --build` to run the project. API is available by `https://
docker-compose down - shot down all ports and protocols.
Commands up and build can be combined docker-compose up --build. Prefer to use this command instead of separated build and up.

***

## Local installation
### Prerequisites
* RVM with Ruby 2.6.5
* PostgreSQL v11
### Guide
* Clone the project
* Install Ruby 2.6.5 via `rvm install 2.6.5`
* Ask `development.key` file and put it to `config/credentials`
* Ask `test.key` file and put it to `config/credentials`
* Install all the libraries - `bundle install`
* Create the database - `rails db:create`
* Migrate the database - `rails db:migrate`
* Create initial data - `rails db:seed`

