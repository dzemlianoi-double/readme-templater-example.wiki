#Technology stack

* Ruby 2.6.5
* Rails 6.0.2.1
* Web Server - Puma + Puma Worker Killer(staging/production), Webrick(development)
* **API query language** - GraphQL
* **Business logic layer** - Trailblazer 2.1(full) + Simple Endpoint
* **Authentication** - JWT Sessions + Doorkeeper
* **Authorization** - Pundit + Rollify
* **Specs** Rspec
* **Admin panel** - custom - Gentellela
* **Pagination** - Pagy
* **Background jobs** - Sidekiq + Sidekiq-cron

##Lintering
Lefthook used for aggregation of next linters:
* Rubocop(Common + Rspec + Performance + Rails)
* Database consistency
* Fasterer
* Reek
* Bundle audit
* Brakeman
* Bundle leak

## Development specific gems
- Pry
- Mailcatcher