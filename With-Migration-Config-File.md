-  create `.snakeormrc.js`
```
let path = require('path')
module.exports = {
	"config": path.resolve(__dirname, 'config'),
	"models-path": path.resolve(__dirname, 'models'),
	"models-path-files-ignore": [],
	"migrations-path": path.resolve(__dirname, 'db/migrations')
}
```

- config
```
{
  "database": "database_test.sqlite3",
  "username": "",
  "password": null,
  "dialect": "sqlite3|mysql",
  "logger": true,
  "autoMigrate": true,
  ...More DialectOptions
}
```

- Migrations [demo](https://github.com/snake-npms/snake-orm/tree/master/test/dialect/mysql/support/db/migrations)

- Models [demo](https://github.com/snake-npms/snake-orm/tree/master/test/dialect/mysql/support/models)

### Usage
```bash
# default path: process.cwd() + .snakeormrc', project root path
let orm = await SnakeOrm.initWithSnakeOrmRcFile(path.resolve(__dirname, 'support/.snakeormrc'))
```
> initWithSnakeOrmRcFile
- runMigrate if need
- load Models & Register them.

