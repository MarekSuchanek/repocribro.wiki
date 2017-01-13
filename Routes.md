
| Route                         | Description                                                            |
|-------------------------------|------------------------------------------------------------------------|
| `/`                           | Landing page with simple information (config variable)                 |
| `/search/<query>`             | Search content (more GET attributes via classical parameters)          |
| `/user/<username>`            | User page with some details from GitHub and user-entered               |
| `/org/<orgname>`              | Organization page (as user page)                                       |
| `/repo/<username>/<reponame>` | Repository page with details                                           |
| `/hidden-repo/<secret>`       | Hidden repositories (secret code requirent, no robots)                 |
| `/hooks/<hookname>`           | GitHub hooks listeners                                                 |
| `/api/*`                      | REST API for search, repository detail and user detail                 |
| `/admin/*`                    | Administration zone with options that are not directly on related page |
| `/auth/github`                | Gateway to the GitHub OAuth                                            |
| `/auth/github/callback`       | Callback for the GitHub OAuth                                          |
