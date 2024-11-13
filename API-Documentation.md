# API Endpoints in Backend

## API Endpoints for `/projects`

| Method   | Endpoint                   | Description                | Request Body              | Response Status & Body                                              |
|----------|----------------------------|----------------------------|---------------------------|---------------------------------------------------------------------|
| `GET`    | `/projects`                | Get all projects           | None                      | `200 OK`, JSON array of projects                                        |
| `POST`   | `/projects`                | Create a new project       | Project JSON              | `201 Created`, JSON of created project                                 |
| `PUT`    | `/projects/{project_id}`   | Update a project's status  | JSON with `status`        | `200 OK`, JSON of updated project                                      |
| `DELETE` | `/projects/{project_id}`   | Delete a project by ID     | None                      | `204 No Content`, no body                                           |
| `GET`    | `/projects/{project_id}`   | Get a project by ID        | None                      | `200 OK`, JSON of project or `404 Not Found` if project doesn't exist  |

## API Endpoints for `/tasks`

| Method   | Endpoint                   | Description                | Request Body              | Response Status & Body                                              |
|----------|----------------------------|----------------------------|---------------------------|---------------------------------------------------------------------|
| `GET`    | `/tasks`                   | Get all tasks              | None                      | `200 OK`, JSON array of tasks                                       |
| `POST`   | `/tasks`                   | Create a new task          | Task JSON                 | `201 Created`, JSON of created task                                 |
| `PUT`    | `/tasks/{taskId}`          | Update a task's status     | JSON with `status`        | `200 OK`, JSON of updated task                                      |
| `DELETE` | `/tasks/{taskId}`          | Delete a task by ID        | None                      | `204 No Content`, no body                                           |
| `GET`    | `/tasks/{taskId}`          | Get a task by ID           | None                      | `200 OK`, JSON of task or `404 Not Found` if task doesn't exist     |
| `GET`    | `/completed`               | Get all completed task     | None                      | `200 OK`, JSON array of completed tasks or `401 Unauthorized` if user isn't signed in         |
| `GET`    | `/trash`                   | Get all trashed tasks      | None                      | `200 OK`, JSON array of trashed tasks or `401 Unauthorized` if user isn't signed in         |
| `PUT`    | `/trash/{taskId}`          | Trash a task by ID         | JSON with `status`        | `204 No Content`, JSON of trashed task or `401 Unauthorized` if user isn't signed in         |
| `PUT`    | `/restore/{taskId}`        | Restore a task by ID       | JSON with `status`        | `204 No Content`, JSON of restored task or `401 Unauthorized` if user isn't signed in         |
