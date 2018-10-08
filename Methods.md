### `Class` Methods
- find (valueOfPrimaryKey) -> it's `[Bomb Method]`
```
let u1 = await User.find(1)
```
> return: `user instance` or `throw Error`

--- 

- findBy (options)
```
let u1 = await User.findBy({username: 'u1', age: 1})
let u2 = await User.findBy('username = ? AND age = ?', 'u2', 2)
```
> return `user instance` or `null`

--- 

- where (options, ...args)
```
let users1 = await User.where({username: 'u1'}).where({age: 1})
let users2 = await User.where({username: 'u1', age: 1})
let users3 = await User.where('username = ?', 'u1')
let users4 = await User.where({username: ['u1', 'u2']})
let users5 = await User.where('age > 10')
let users6 = await users5.where({username: 'ua'})
```
> return `user instance array` or `[]`

--- 

- not (options)
```
let users1 = await User.not({username: 'u1'})
let users2 = await User.not({username: null})
let users3 = await User.not({username: ['u1', 'u2']})
```
> return `user instance array` or `[]`

--- 

- select (fields) 
```
let users1 = await User.where({username: 'ua'}).select('username')
let users2 = await User.where({username: 'ua'}).select('username', 'age')
let users3 = await User.where({username: 'ua'}).select(['username', 'age'])
```
> return `user instance array` or `[]`, instance only have select columns

--- 

- order (options)
```
let users1 = await User.order('username')
let users2 = await User.order('username asc')
let users3 = await User.order('age desc')
let users4 = await User.order(['age desc', 'username'])
let users5 = await User.order([{age: 'desc'}, 'username'])
```

--- 

- group (fields)
```
let users1 = await User.where({username: 'ua'}).group('username').select('username')
```

--- 

- having (options, ...args) 
```
let users1 = await User.group('username', 'age').having('age > 10').select('username', 'age')
let users2 = await User.group('username', 'age').having('age > 10').select('username', 'age')
let users3 = await User.group('username', 'age').having({age: 100, username: 'ua'}).select('username', 'age')
```

--- 

- limit (limit)
```
let users1 = await User.limit(1)
```
> return `User instance Array` or `[]`

--- 

- offset (offset)
```
let users1 = await User.limit(5).offset(1)
```

--- 

- paginate (page, perPage)
```
let users1 = await User.paginate(1, 20)
```

--- 

- count ()
```
let countUser = await User.count()
```

--- 

- sum (field)
```
let sumAge = await User.sum('age')
```

--- 

- avg (field)
```
let avgAge = await User.avg('age')
```

--- 

- min (field)
```
let minAge = await User.min('age')
```

--- 

- max (field)
```
let maxAge = await User.max('age')
```

--- 

- withTransaction(blockAfn)
```
await User.withTransaction(async () => {		
    let u = await User.create({username: 'zhangsi', age: 3})
    await u.update({username: 'zhangsi'})
  })
})
```

--- 

- findOrCreateBy (object, blockAfn)
```
let u1 = await User.findOrCreateBy({username: 'find-or-create-by'}, (u) => {u.age = 21})
```

--- 

- create(object, blockAfn)
```
let u1 = await User.create({username: 'zhangsan', age: 20})
let u2 = await User.create({username: 'zhangsan', age: 20})
let u3 = await User.create({username: 'zhangsan'}, (u) => {
  u.age = 20
})
```

--- 

- updateAll(object)
```
await User.create({username: 'update-all', age: 18})
await User.create({username: 'update-all', age: 19})
await User.where({username: 'update-all'}).updateAll({age: 20})
```
> return `affectedRowCount`

### `Instance` Methods
- update(object, blockAfn)
```
let u1 = await User.create({username: 'zhangsan', age: 20})
await u1.update({username: 'lisi2'}, (u) => {
  u.age = 21
})
```

--- 

- save()
```
let u1 = await User.create({username: 'zhangsan', age: 20})
u1.username = 'lisi'
await u1.save()
```

--- 

- increment(field, value)
```
let u1 = await User.create({username: 'zhangsan', age: 20})
await u1.increment('age', 10)
```

--- 

- decrement(field, value)
```
let u1 = await User.create({username: 'zhangsan', age: 20})
await u1.decrement('age', 5)
```

