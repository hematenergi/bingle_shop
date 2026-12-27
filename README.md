# Bingle Shop

*July–August 2022*

I built this shop API for the Gold assessment at Binar Academy. I used Express for the routes and Sequelize to model users, items, and orders in PostgreSQL.

The part worth reading is how an order fits together. An [order](models/orders.model.js) can contain several [items](models/items.model.js). The [order item](models/orderItems.model.js) records how many of each the customer ordered.

One of my [last fixes](https://github.com/hematenergi/bingle_shop/commit/83d0535fdb04a697b0075842664c341dad2409fa) changed the stock check in the order controller. I had been comparing each product’s stock with the total quantity of every item in the cart. That meant adding a shirt could change whether a pair of shoes appeared to be in stock.
