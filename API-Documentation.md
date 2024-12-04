# API Endpoints in Backend

## API Endpoint for `/user`

### `GET` /user
Get information about the current user

Example Response:
```js
{
  username: '', // not implemented
  email: 'bob@email.com',
}
```

## API Endpoints for `/projects`

| Method   | Endpoint                   | Description                | Request Body              | Response Status & Body                                              |
|----------|----------------------------|----------------------------|---------------------------|------------------------------------------------------|
| `GET`    | `/projects`                | Get all projects           | None                      | `200 OK`, Project JSON array                                  |
| `POST`   | `/projects`                | Create a new project       | Project JSON              | `201 Created`, JSON of created project                                 |
| `PUT`    | `/projects/{project_id}`   | Update a project           | Updated Project JSON      | `200 OK`, JSON of updated project <br> `404 Not Found`, if project doesn't exist |
| `DELETE` | `/projects/{project_id}`   | Delete a project by ID     | None                      | `204 No Content`, no body <br> `404 Not Found`, if project doesn't exist |
| `GET`    | `/projects/{project_id}`   | Get a project by ID        | None                      | `200 OK`, Project JSON <br> `404 Not Found`, if project doesn't exist |
| `PUT`    | `/trash/{projectId}`       | Trash a project by ID      | None                      | `204 No Content`, JSON of trashed project <br> `404 Not Found` if project doesn't exist |
| `PUT`    | `/restore/{projectId}}`    | Restore a project by ID    | None                      | `204 No Content`, JSON of restored project <br> `404 Not Found` if project doesn't exist |

Example Project JSON Body:
```js
{
  name: 'A Fancy Project Name',
  description: 'Hmm yes what a fancy project',
}
```

Example Project JSON Response:
```js
{
  id: 15,
  name: 'A Fancy Project Name',
  description: 'Hmm yes what a fancy project',
  userEmail: 'bob@email.com',
}
```

## API Endpoints for `/tasks`

| Method   | Endpoint                   | Description                | Request Body              | Response Status & Body                                              |
|----------|----------------------------|----------------------------|---------------------------|---------------------------------------------------------------------|
| `GET`    | `/tasks`                   | Get all tasks              | None                      | `200 OK`, JSON array of tasks                                       |
| `POST`   | `/tasks`                   | Create a new task          | Task JSON                 | `201 Created`, JSON of created task                                 |
| `PUT`    | `/tasks/{taskId}`          | Update a task              | Task JSON                 | `200 OK`, JSON of updated task  <br> `404 Not Found` if task doesn't exist |
| `DELETE` | `/tasks/{taskId}`          | Delete a task by ID        | None                      | `204 No Content`, no body <br> `404 Not Found` if task doesn't exist |
| `GET`    | `/tasks/{taskId}`          | Get a task by ID           | None                      | `200 OK`, Task JSON <br> `404 Not Found` if task doesn't exist |
| `GET`    | `/completed`               | Get all completed task     | None                      | `200 OK`, JSON array of completed tasks |
| `GET`    | `/trash`                   | Get all trashed tasks      | None                      | `200 OK`, JSON array of trashed tasks |
| `PUT`    | `/trash/{taskId}`          | Trash a task by ID         | None                      | `204 No Content`, JSON of trashed task <br> `404 Not Found` if task doesn't exist |
| `PUT`    | `/restore/{taskId}`        | Restore a task by ID       | None                      | `204 No Content`, JSON of restored task <br> `404 Not Found` if task doesn't exist |

Example Task JSON Body:
```js
{
  name: 'Do the Thing!',
  description: 'The thing! You know, the thing!',
  status: 0, // 0: incomplete, 1: complete
  projectId: 15,
  dueDate: '01/12/2025',
  priority: 1, // 1: low, 2: medium, 3: high
}
```

Example Task JSON Response
```js
{
  id: 55,
  name: 'Do the Thing!',
  description: 'The thing! You know, the thing!',
  status: 0,
  projectId: 15,
  dueDate: '01/12/2025',
  priority: 1,
  userEmail: 'bob@email.com',
}
```