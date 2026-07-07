# plain — starter registry

`registry.json` is the catalog the plain admin reads under **Appearance → Browse more**.
Each entry points at a theme/starter folder in some repo; the admin renders a **live
preview** of it and, on **Install**, copies that folder into the user's own site.

Entry fields: `id`, `title`, `description`, `category`, `repo`, `ref`, `path`.
Add a theme by opening a PR that appends an entry (and passes the quality floor).
