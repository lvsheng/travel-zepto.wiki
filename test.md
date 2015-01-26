# 增加T豆
<h2 id="1-addscores-t-">1.addScores增加T豆接口</h2>
<h4 id="-t-">使用场景：给任意一个用户增加T豆。</h4>
<p>接口会依次操作user_scores、tdou_record个表，默认是在一个数据库事务中操作，也可以用参数no_trans指定不开启事务。</p>
<h4 id="-">参数说明：</h4>

```php
'user_id'               //用户ID
'props_id'              //服务ID
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'scores_money'          //增加充值豆
'scores_other'          //增加活动豆
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addScores前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'str_ext'               //表tdou_record 的字符串扩展字段
'int_ext'               //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$order_id.$auth_key);  $auth_key 分配 props_id时附带
```

```php
$arrInput = array(
    'user_id' =&gt; 1496,
    'props_id' =&gt; 2000020,     //业务ID 
    'scores_money' =&gt; 4000,    //扣减用户T豆数
    'scores_other' =&gt; 6000,    //扣减用户T豆数 
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::addScores($arrInput);
//$ret = Tieba_Service::call('tbmall', 'addScores', $arrInput, NULL, NULL, 'post', 'php', 'utf-8');
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [user_id] =&gt; 1496
            [left_scores] =&gt; Array  //加T豆后，用户T豆情况
                (
                    [scores_total] =&gt; 10400
                    [scores_money] =&gt; 4000
                    [scores_other] =&gt; 6400
                )
            [add_scores] =&gt; Array   //加T豆信息
                (
                    [add_scores_total] =&gt; 6000
                )
            [order_id] =&gt; 20000108418684725210276891413774124
        )
    [ie] =&gt; utf-8
)
```

```php
'add_user_id'           //增加T豆的用户uid
'del_user_id'           //扣减用户uid
'order_id'              //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
'add_scores'          //加T豆数（正在增加的活动、充值豆，函数内部分配）
'props_id'          //业务ID
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
```

```php
//1.扣减A用户100000T豆，记录4000手续费。
$arrInput = array(
    'user_id' =&gt; 1496,         //用户A uid
    'props_socres' =&gt; 10000,   //扣减用户T豆数
    'order_id' =&gt; '20000108418684714481128951413685200', //订单ID
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID  
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 12 ,       //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 0,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
//2. 给用户B增加T豆
$arrInput = array(
    'add_user_id' =&gt; 5,           //增加T豆的用户B uid
    'del_user_id' =&gt; 1496,        //扣减T豆的用户A uid
    'order_id' =&gt; '20000108418684714481128951413685200',             //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
    'add_scores' =&gt; 4000,         //加T豆数（正在增加的活动、充值豆，函数内部分配）
    'props_id'  =&gt;  2000020      //业务ID
    'to_ucenter'  =&gt; 0,          //0-不对帐 ;1-对账到user
    'ueg_feature'  =&gt; '',         //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
);
$ret = Service_Mall_Mall::addUserScoresOrder($arrInput);
print_r($ret);
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (

        )
    [ie] =&gt; utf-8
)
//3.对账到ucenter
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$user_id,'type'=&gt;1));
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$add_user_id,'type'=&gt;1));
```
<h4 id="-">按场景介绍使用规则：</h4>
<p><em>1.给abc用户加10000T豆，其中4000充值豆，6000活动豆</em></p>

```php
'user_id'               //用户ID
'props_id'              //服务ID
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'scores_money'          //增加充值豆
'scores_other'          //增加活动豆
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addScores前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'str_ext'               //表tdou_record 的字符串扩展字段
'int_ext'               //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$order_id.$auth_key);  $auth_key 分配 props_id时附带
```

```php
$arrInput = array(
    'user_id' =&gt; 1496,
    'props_id' =&gt; 2000020,     //业务ID 
    'scores_money' =&gt; 4000,    //扣减用户T豆数
    'scores_other' =&gt; 6000,    //扣减用户T豆数 
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::addScores($arrInput);
//$ret = Tieba_Service::call('tbmall', 'addScores', $arrInput, NULL, NULL, 'post', 'php', 'utf-8');
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [user_id] =&gt; 1496
            [left_scores] =&gt; Array  //加T豆后，用户T豆情况
                (
                    [scores_total] =&gt; 10400
                    [scores_money] =&gt; 4000
                    [scores_other] =&gt; 6400
                )
            [add_scores] =&gt; Array   //加T豆信息
                (
                    [add_scores_total] =&gt; 6000
                )
            [order_id] =&gt; 20000108418684725210276891413774124
        )
    [ie] =&gt; utf-8
)
```

```php
'add_user_id'           //增加T豆的用户uid
'del_user_id'           //扣减用户uid
'order_id'              //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
'add_scores'          //加T豆数（正在增加的活动、充值豆，函数内部分配）
'props_id'          //业务ID
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
```

```php
//1.扣减A用户100000T豆，记录4000手续费。
$arrInput = array(
    'user_id' =&gt; 1496,         //用户A uid
    'props_socres' =&gt; 10000,   //扣减用户T豆数
    'order_id' =&gt; '20000108418684714481128951413685200', //订单ID
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID  
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 12 ,       //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 0,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
//2. 给用户B增加T豆
$arrInput = array(
    'add_user_id' =&gt; 5,           //增加T豆的用户B uid
    'del_user_id' =&gt; 1496,        //扣减T豆的用户A uid
    'order_id' =&gt; '20000108418684714481128951413685200',             //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
    'add_scores' =&gt; 4000,         //加T豆数（正在增加的活动、充值豆，函数内部分配）
    'props_id'  =&gt;  2000020      //业务ID
    'to_ucenter'  =&gt; 0,          //0-不对帐 ;1-对账到user
    'ueg_feature'  =&gt; '',         //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
);
$ret = Service_Mall_Mall::addUserScoresOrder($arrInput);
print_r($ret);
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (

        )
    [ie] =&gt; utf-8
)
//3.对账到ucenter
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$user_id,'type'=&gt;1));
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$add_user_id,'type'=&gt;1));
```
<h2 id="2-adduserscoresorder-t-">2. addUserScoresOrder 两个用户流转T豆专用</h2>
<h4 id="-">使用场景</h4>
<p>本函数只供T豆由用户A流转到用户B用。在调用之前必须调用减用户A T豆的函数（reduceUserScoresOrder）</p>
<h4 id="-">参数说明：</h4>

```php
'user_id'               //用户ID
'props_id'              //服务ID
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'scores_money'          //增加充值豆
'scores_other'          //增加活动豆
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addScores前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'str_ext'               //表tdou_record 的字符串扩展字段
'int_ext'               //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$order_id.$auth_key);  $auth_key 分配 props_id时附带
```

```php
$arrInput = array(
    'user_id' =&gt; 1496,
    'props_id' =&gt; 2000020,     //业务ID 
    'scores_money' =&gt; 4000,    //扣减用户T豆数
    'scores_other' =&gt; 6000,    //扣减用户T豆数 
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::addScores($arrInput);
//$ret = Tieba_Service::call('tbmall', 'addScores', $arrInput, NULL, NULL, 'post', 'php', 'utf-8');
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [user_id] =&gt; 1496
            [left_scores] =&gt; Array  //加T豆后，用户T豆情况
                (
                    [scores_total] =&gt; 10400
                    [scores_money] =&gt; 4000
                    [scores_other] =&gt; 6400
                )
            [add_scores] =&gt; Array   //加T豆信息
                (
                    [add_scores_total] =&gt; 6000
                )
            [order_id] =&gt; 20000108418684725210276891413774124
        )
    [ie] =&gt; utf-8
)
```

```php
'add_user_id'           //增加T豆的用户uid
'del_user_id'           //扣减用户uid
'order_id'              //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
'add_scores'          //加T豆数（正在增加的活动、充值豆，函数内部分配）
'props_id'          //业务ID
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
```

```php
//1.扣减A用户100000T豆，记录4000手续费。
$arrInput = array(
    'user_id' =&gt; 1496,         //用户A uid
    'props_socres' =&gt; 10000,   //扣减用户T豆数
    'order_id' =&gt; '20000108418684714481128951413685200', //订单ID
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID  
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 12 ,       //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 0,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
//2. 给用户B增加T豆
$arrInput = array(
    'add_user_id' =&gt; 5,           //增加T豆的用户B uid
    'del_user_id' =&gt; 1496,        //扣减T豆的用户A uid
    'order_id' =&gt; '20000108418684714481128951413685200',             //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
    'add_scores' =&gt; 4000,         //加T豆数（正在增加的活动、充值豆，函数内部分配）
    'props_id'  =&gt;  2000020      //业务ID
    'to_ucenter'  =&gt; 0,          //0-不对帐 ;1-对账到user
    'ueg_feature'  =&gt; '',         //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
);
$ret = Service_Mall_Mall::addUserScoresOrder($arrInput);
print_r($ret);
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (

        )
    [ie] =&gt; utf-8
)
//3.对账到ucenter
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$user_id,'type'=&gt;1));
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$add_user_id,'type'=&gt;1));
```
<h4 id="-">按场景介绍使用规则：</h4>
<p><em>1.给用户A扣减10000T豆，其中6000是手续费，其中4000给用户B。</em></p>

```php
'user_id'               //用户ID
'props_id'              //服务ID
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'scores_money'          //增加充值豆
'scores_other'          //增加活动豆
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addScores前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'str_ext'               //表tdou_record 的字符串扩展字段
'int_ext'               //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$order_id.$auth_key);  $auth_key 分配 props_id时附带
```

```php
$arrInput = array(
    'user_id' =&gt; 1496,
    'props_id' =&gt; 2000020,     //业务ID 
    'scores_money' =&gt; 4000,    //扣减用户T豆数
    'scores_other' =&gt; 6000,    //扣减用户T豆数 
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::addScores($arrInput);
//$ret = Tieba_Service::call('tbmall', 'addScores', $arrInput, NULL, NULL, 'post', 'php', 'utf-8');
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [user_id] =&gt; 1496
            [left_scores] =&gt; Array  //加T豆后，用户T豆情况
                (
                    [scores_total] =&gt; 10400
                    [scores_money] =&gt; 4000
                    [scores_other] =&gt; 6400
                )
            [add_scores] =&gt; Array   //加T豆信息
                (
                    [add_scores_total] =&gt; 6000
                )
            [order_id] =&gt; 20000108418684725210276891413774124
        )
    [ie] =&gt; utf-8
)
```

```php
'add_user_id'           //增加T豆的用户uid
'del_user_id'           //扣减用户uid
'order_id'              //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
'add_scores'          //加T豆数（正在增加的活动、充值豆，函数内部分配）
'props_id'          //业务ID
'to_ucenter'            //0-不对帐 ;1-对账到user
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
```

```php
//1.扣减A用户100000T豆，记录4000手续费。
$arrInput = array(
    'user_id' =&gt; 1496,         //用户A uid
    'props_socres' =&gt; 10000,   //扣减用户T豆数
    'order_id' =&gt; '20000108418684714481128951413685200', //订单ID
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID  
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 12 ,       //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 0,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
//2. 给用户B增加T豆
$arrInput = array(
    'add_user_id' =&gt; 5,           //增加T豆的用户B uid
    'del_user_id' =&gt; 1496,        //扣减T豆的用户A uid
    'order_id' =&gt; '20000108418684714481128951413685200',             //订单ID，必须是减T豆操作（reduceUserScoresOrder）时的order_id
    'add_scores' =&gt; 4000,         //加T豆数（正在增加的活动、充值豆，函数内部分配）
    'props_id'  =&gt;  2000020      //业务ID
    'to_ucenter'  =&gt; 0,          //0-不对帐 ;1-对账到user
    'ueg_feature'  =&gt; '',         //调用ueg接口扣返回的特征串，以后调用addUserScoresOrder 前必须调用ueg接口。
);
$ret = Service_Mall_Mall::addUserScoresOrder($arrInput);
print_r($ret);
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (

        )
    [ie] =&gt; utf-8
)
//3.对账到ucenter
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$user_id,'type'=&gt;1));
Service_Mall_Mall::recoverUsercenter(array('user_id'=&gt;$add_user_id,'type'=&gt;1));
```
<h4 id="-">错误码</h4>
<div class="ng-scope"><div class="block-callout block-show-callout  type-info"><ul>
<li>210009 ERR_PARAM_ERROR  参数错误</li>
<li>210006 ERR_DB_QUERY_FAIL 数据库错误</li>
<li>2270013 ERR_TBMALL_ORDER_ALREADY_EXIST 订单已存在</li>
</ul>
</div></div>