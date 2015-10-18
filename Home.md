Welcome to the moa-middleware-rate-cache wiki!

use in moajs project

```
// rate-cache
var redis = require('../../../config/redis')();
var rate_cache = require('moa-middleware-rate-cache');
var r2 = new rate_cache(redis,'xxxxx_key111');

// console.dir(r2)
// pay_num:pay_num,
// openid: _openid
var rate_cache_config = function(req, res, next){
  var _openid = req.body.owner_id;
  rate_cache.uni_key = _openid + "_create_order";

  next();
}

/**
 * 创建订单api
 */ 
router.post('/', $middlewares.check_api_token,rate_cache_config, r2.middleware, $.api.create(r2));

```

controllers

```
create: function (r2) {
    return function (req, res, next) {
      var user_id = req.api_user._id;
  
      Order.create({product_name: req.body.product_name,product_count: req.body.product_count,all_price: req.body.all_price,status: req.body.status,delivery_num: req.body.delivery_num,pay_num: req.body.pay_num,activity_id: req.body.activity_id,owner_id: req.body.owner_id,contact_id: req.body.contact_id}, function (err, order) {
        if (err) {
          return res.api_error(err);
        }
        
        r2.mark_key_exist();
        
        res.json({
          order : order
        })
      });
    }
  },
```