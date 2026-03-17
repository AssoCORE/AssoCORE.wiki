# Back-end entrypoints

## Overview

### User entrypoints

| Entrypoint                          | Method | Parameters                  | Description                         |
| :---------------------------------- | :----- | :-------------------------- | :---------------------------------- |
| /user/login                         | GET    | -                           | Login function                      |
| /user/create                        | POST   | body                        | Create user                         |
| /user/update                        | PUT    | body                        | Update user                         |
| /user/delete/{user_id}              | DELETE | user_id (path)              | Delete user                         |
| /user/{user_id}                     | GET    | user_id (path)              | Get a specific user                 |
| /user/                              | GET    | -                           | Get all users                       |

#### Notifications

| Entrypoint                                      | Method | Parameters                        | Description                          |
| :----------------------------------------------- | :----- | :-------------------------------- | :----------------------------------- |
| /user/notification                              | GET    | -                                 | Get all notifications                |
| /user/notification/{notification_id}             | GET    | notification_id (path)            | Get specific notification            |
| /user/notification/{notification_id}             | DELETE | notification_id (path)            | Delete notification                  |
| /user/notification/read/{notification_id}        | PUT    | notification_id (path)            | Mark notification as read            |
| /user/notification/unread/{notification_id}      | PUT    | notification_id (path)            | Mark notification as unread          |

---

### Event entrypoints

| Entrypoint                               | Method | Parameters              | Description                      |
| :---------------------------------------- | :----- | :---------------------- | :------------------------------- |
| /event/                                   | GET    | -                       | Get all events                   |
| /event/{event_id}                         | GET    | event_id (path)         | Get a specific event             |
| /event/                                   | POST   | body                    | Create a new event               |
| /event/{event_id}                         | PUT    | event_id (path)         | Modify an event                  |
| /event/{event_id}/description             | PUT    | event_id (path), body   | Modify event description         |
| /event/{event_id}/start_date              | PUT    | event_id (path), body   | Modify event start date          |
| /event/{event_id}/end_date                | PUT    | event_id (path), body   | Modify event end date            |
| /event/{event_id}/invitations             | PUT    | event_id (path), body   | Modify event invitations         |
| /event/{event_id}                         | DELETE | event_id (path)         | Delete an event                  |

---

### Application entrypoints

(Base path: `/apps`)

#### Cloud (NextCloud)

| Entrypoint                                  | Method | Parameters                     | Description                                      |
| :------------------------------------------- | :----- | :----------------------------- | :----------------------------------------------- |
| /apps/cloud/                                 | GET    | -                              | Access root of NextCloud                         |
| /apps/cloud/?dir={dir}                       | GET    | dir (query)                    | Access specific directory                        |
| /apps/cloud/?dir={dir}&file={file}           | GET    | dir, file (query)              | Access specific file                             |
| /apps/cloud/search/{filename}                | GET    | filename (path)                | Search file in NextCloud                         |

#### File Viewer

| Entrypoint                 | Method | Parameters      | Description                          |
| :-------------------------- | :----- | :-------------- | :----------------------------------- |
| /apps/file/{id}             | GET    | id (path)       | Access file viewer                   |

#### Calendar

| Entrypoint                          | Method | Parameters            | Description                          |
| :---------------------------------- | :----- | :-------------------- | :----------------------------------- |
| /apps/calendar/                     | GET    | -                     | Access calendar                      |
| /apps/calendar/view={viewType}      | GET    | viewType (path/query) | Access calendar with specific view   |

#### Contacts

| Entrypoint                      | Method | Parameters          | Description                         |
| :------------------------------- | :----- | :------------------ | :---------------------------------- |
| /apps/contact/                   | GET    | -                   | Get all contacts                    |
| /apps/contact/{contact_id}       | GET    | contact_id (path)   | Get specific contact                |

#### Notes

| Entrypoint                   | Method | Parameters        | Description                         |
| :---------------------------- | :----- | :---------------- | :---------------------------------- |
| /apps/notes/                  | GET    | -                 | Get all notes                       |
| /apps/notes/{note_id}         | GET    | note_id (path)    | Get specific note                   |

# Response

As of now, every root returns 200.