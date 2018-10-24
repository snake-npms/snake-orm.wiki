### Usage
```bash
const SnakeOrm = require('snake-orm')
let snakeOrmProxy = SnakeOrm.getOrCreateSnakeOrmProxy('database_test', 'root', null, {dialect: 'mysql', host: 'localhost', logger: true})
# must register Models Path, after register will auto call Model onRegister
await snakeOrmProxy.registerModelsWithPath(path.resolve(__dirname, './app/models'))
```
### Models
- User
```bash
const { SnakeModel }  = require('snake-orm')
class User extends SnakeModel {
        static get database () {
		return 'database_test'
	}
	
	# custom table name
	# static get table () {
	# 	return 'users'
	# }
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
```bash
const { SnakeModel }  = require('snake-orm')
class Wallet extends SnakeModel {	
	# custom table name
	# static get table () {
	# 	return 'wallets'
	# }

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
```bash
const { SnakeModel } = require('../../../../../index')
class Order extends SnakeModel {	
	# custom table name
	# static get table () {
	# 	return 'orders'
	# }
	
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
```bash
const { SnakeModel } = require('../../../../../index')
class OrderItem extends SnakeModel {
	
	# custom table name
	# static get table () {
	# 	return 'order_items'
	# }
	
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
```bash
# hasOne('wallet')
await user.getWallet()
# hasMany('orders')
await user.getOrders()
# hasMany('orderItems', {through: 'orders'})
await user.getOrderItems()
# belongsTo('user')
await wallet.getUser()
# belongsTo('order')
await orderItem.getOrder()
```
- Set
```bash
# hasOne
await user.setWallet(wallet)
# hasMany
await user.setOrders(orders)
await user.addOrders(orders)
await user.minusOrders(orders)
# hasMany through
await user.setOrderItems(orderItems)   // change all association
await User.addOrderItems(orderItems)   // append
await User.minusOrderItems(orderItems) // minus
```