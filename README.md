[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE.md)

# Grocery List Manager Database

PostgreSQL schema of the Grocery List Manager. Among our services only
[`db-backend`](https://github.com/SDEgrocerylistmanager/db-backend) reads and writes these tables.
Authentik keeps its own tables in the same `grocery` database and creates them itself.

## Files

| Path | Content |
|---|---|
| `init/init_tables.sql` | Entry point: creates the tables below, in this order |
| `init/tables/users.sql` | Users: id (the JWT `sub`), username, password hash, optional email and `telegram_chat_id` |
| `init/tables/categories.sql` | Category names, referenced by items and products |
| `init/tables/lists.sql` | Grocery lists and their owner |
| `init/tables/list_items.sql` | Items: name, category, quantity, owner |
| `init/tables/products.sql` | Products, one per name and category |
| `init/tables/product_history.sql` | Products each user has added, used for the suggestions |
| `init/populate/categories.sql` | Empty: the departments are inserted by `db-backend` (see below) |

## How it is used

`grocery-deploy` includes this repository as the `database` submodule and mounts `init/` as
`/docker-entrypoint-initdb.d` of the `postgres` container, so `init_tables.sql` runs only the
first time the database starts, on an empty volume. `db-backend/compose.test.yml` does the same
for the tests.

The schema here is the starting point. At startup `db-backend` applies its own migrations on top
of it: they attach items to lists (`list_items.list_id`), make the password optional for
Authentik users, add `disabled_authentik_subjects`, and insert the 8 departments into
`categories`.

## Development

`make init` enables the commit message hook.

## Authors
- Palmieri Filippo @FilizZPalm
- Radice Lorenzo @radix54

## License
Copyright (C) 2026  Palmieri Filippo, Radice Lorenzo

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
