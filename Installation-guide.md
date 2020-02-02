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
* Run `docker-compose up --build` to run the project. API is available by URL `https://localhost:3000/`
* Run `docker-compose down` - to shut down all ports and protocols.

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
* Ask the developers to provide
* Migrate the database - `rails db:migrate`
* Create initial data - `rails db:seed`
* Start server - `rails s`

