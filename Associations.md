### Usage
```bash
const SnakeOrm = require('snake-orm')
let snakeOrmProxy = SnakeOrm.getOrCreateSnakeOrmProxy('database_test', 'root', null, {dialect: 'mysql', host: 'localhost', logger: true})
# must register Models Path, after register will auto call Model onRegister
await snakeOrmProxy.registerModelsWithPath(path.resolve(__dirname, './app/models'))
```
### Models
- User
```
const { SnakeModel }  = require('snake-orm')
class User extends SnakeModel {
        static get database () {
		return 'database_test'
	}
	
	// custom table name
	// static get table () {
	// 	return 'users'
	// }
	static onRegister () {
		this.hasOne('wallet')
		this.hasMany('orders')
		this.hasMany('orderItems', {through: 'orders'})
	}

	constructor (values) {
		super(...arguments)
	}
}
module.exports = User
```
- Wallet 
```
const { SnakeModel }  = require('snake-orm')
class Wallet extends SnakeModel {	
	// custom table name
	// static get table () {
	// 	return 'wallets'
	// }

	static onRegister () {
		this.belongsTo('user')
	}
	
	constructor (values) {
		super(...arguments)
	}
}
module.exports = Wallet
```
- Order
```
const { SnakeModel } = require('../../../../../index')
class Order extends SnakeModel {	
	// custom table name
	// static get table () {
	// 	return 'orders'
	// }
	
	static onRegister () {
		this.belongsTo('user')
	}
	
	constructor (values) {
		super(...arguments)
	}
}
module.exports = Order
```
- OrderItem
```
const { SnakeModel } = require('../../../../../index')
class OrderItem extends SnakeModel {
	
	// custom table name
	// static get table () {
	// 	return 'order_items'
	// }
	
	static onRegister () {
		this.belongsTo('order')
	}
	
	constructor (values) {
		super(...arguments)
	}
}
module.exports = OrderItem
```

### Methods
- joins
```
User.joins('wallet')
User.joins('orders')
User.joins('orderItems')
Wallet.join('user')
OrderItem.join('order')
```
- Query
```
await User.getWallet()
await User.getOrders()
await User.getOrderItems()
await Wallet.getUser()
await OrderItem.getOrder()
```
- Set
```
await User.setWallet(wallet)
await User.setOrders(orders)
await User.setOrderItems(orderItems)
```