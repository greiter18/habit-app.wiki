## User

| column      | Data Type | validations     |
| :---        |    :----:   |          ---: |
| id      | integer       | presence   |
| first_name      | string       | presence   |
| last_name      | string       | presence   |
| email   | string        | presence    |
| password  | string        | presence    |
| created_at   | datetime        | presence    |  



## Habit

| column      | Data Type | validations     |
| :---        |    :----:   |          ---: |
| id      | integer       | presence   |
| user_id      | integer       | presence   |
| title  | string        | presence    |
| type  | string        | presence    |
| reminder  | string        | presence    |
| date  | array        | presence    |
| created_at   | datetime        | presence    |
  