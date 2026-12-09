# API Testing — JSONPlaceholder (Postman)

Base URL: `https://jsonplaceholder.typicode.com`

JSONPlaceholder is a public fake REST API: it returns realistic responses but does not persist changes. Checks below compare expected vs actual results; where the fake API differs from a real one, the expected real-world behavior is noted.

| # | Request | Check | Expected | Actual | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /users/1` | Existing user is returned | 200 OK, user object with id = 1 | 200 OK, `"name": "Leanne Graham"` | Pass |
| 2 | `GET /users/999` | Non-existent user | 404 Not Found | 404, body `{}` | Pass (a real API should also return an error message) |
| 3 | `POST /posts` with title, body, userId | Resource is created | 201 Created, sent fields + new id | 201, all fields returned, `"id": 101` | Pass |
| 4 | `GET /posts/101` after #3 | Created data is persisted | 200 OK with the created post | 404 Not Found | Expected for a fake API; on a real API this would be a Critical defect (201 returned, data lost) |
| 5 | `PATCH /posts/1` with `{"title": "Updated title"}` | Partial update keeps other fields | 200 OK, title changed, body and userId unchanged | As expected | Pass |
| 6 | `PUT /posts/1` with `{"title": "Updated title"}` | Full replacement | 200 OK, object replaced | Only `title` and `id` returned; `body`, `userId` removed | Pass (PUT replaces the whole object; a real API should follow its docs: full replace or 400 for missing fields) |
| 7 | `DELETE /posts/1` | Resource is deleted | 200 / 204 | 200, body `{}` | Pass |
| 8 | `GET /posts/1` after #7 | Deleted data is gone | 404 on a real API | 200, post still returned | Expected for a fake API; on a real API this would be a defect |
| 9 | `POST /posts` with `{}` | Validation of required fields | 400 Bad Request with an error message (if fields are required) | 201 Created, `{"id": 101}` | Fake API accepts any body; on a real API this would be a validation defect |

## Key takeaways

- Always verify a POST with a follow-up GET: a 201 is only the server's claim.
- 404 means the resource or address does not exist; 400 means the address is valid but the data is wrong.
- PATCH changes only the sent fields; PUT replaces the whole object.
