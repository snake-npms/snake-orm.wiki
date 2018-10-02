```bash
let SnackeOrm = require('snake-orm')
SnakeOrm.getOrCreateSnakeOrmProxy(database, username, password, {
    dialect: ['mysql'|'sqlite3'], 
    host: 'localhost', 
    logger: true,
    waitForConnections: true,
    connectionLimit: 10
    queueLimit: 0 
  })
```
more config look [mysql2](https://github.com/sidorares/node-mysql2)