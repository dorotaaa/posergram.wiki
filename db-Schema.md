## # users
| column name | data type | details |
| :---        |     :---      |          :--- |
| id  | integer     | not null, primary key   |
| username     | string     | not null, unique, indexed   |
| password_digest  | string     | not null  |
| session_token     | string     | not null, unique, indexed   |
| created_at  | string     | not null  |
| updated_at     | string     | not null |

* index on :username, unique: true

## # photos
| column name | data type | details |
| :---        |     :---      |          :--- |
| id  | integer     | not null, primary key   |
| user_id     | integer     | not null, foreign key, indexed   |
| caption  | text     |   |
| image_url     | string     |   |
| created_at  | string     | not null  |
| updated_at     | string     | not null |

* index on :user_id
* photos belong to users

## # comments
| column name | data type | details |
| :---        |     :---      |          :--- |
| id  | integer     | not null, primary key   |
| user_id     | integer     | not null, foreign key, indexed   |
| photo_id  | integer     |  not null, foreign key, indexed |
| body     | text     |   |
| created_at  | string     | not null  |
| updated_at     | string     | not null |

* index on :user_id, :photo_id
* comments belong to users, photos

## # likes
| column name | data type | details |
| :---        |     :---      |          :--- |
| id  | integer     | not null, primary key   |
| user_id     | integer     | not null, foreign key, indexed   |
| photo_id  | integer     |  not null, foreign key, indexed |
| created_at  | string     | not null  |
| updated_at     | string     | not null |

* index on :user_id, :photo_id

## # follows
| column name | data type | details |
| :---        |     :---      |          :--- |
| id  | integer     | not null, primary key   |
| user_id     | integer     | not null, foreign key, indexed   |
| following_id  | integer     |  not null, foreign key, indexed |
| follows  | boolean     |  not null |
| created_at  | string     | not null  |
| updated_at     | string     | not null |

* index on :user_id, :following_id
