Users
* `column name       type     data        `
* `id -               integer  null, false `
* `password_digest -  string   null, false `
* `session_token -    string   null, false `
* `email   -          string   null, false `
* `description -      text     null, false`

HostingLocations
* `column name       type     data        `
* `id  -              integer  null, false `
* `owner_id   -       integer  null, false, index`
* `location   -       string   null, false`

Reservations
* `hosting_location_id -integer null, false`
* `dates        -       date    null, false`
* `reserver_id     -    integer null, false`
* `description - text null,false`

Reviews (polymorphic)
* `id - integer - null, false`
* `review_type - string(user or location)`
* `body- text `
* `rating - integer(1-5)`
