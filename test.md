# 扣减T豆
<h4 id="-">描述</h4>
<p>接口会依次操作图中3个表，默认是在一个数据库事务中操作，也可以用参数no_trans指定不开启事务。
<img src="http://wiki.baidu.com/download/attachments/40187000/image2014-10-19%2012%3A26%3A43.png?version=1&amp;modificationDate=1413692802000&amp;api=v2" width="550px"></p>
<h4 id="-">参数说明</h4>
<code class="doc-code ng-hide" data-mode="undefined">'user_id'               //用户ID
'props_scores'          //消耗总T豆,
'props_id'              //道具id/服务ID，PM分配
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'props_name'            //道具名称,
'order_type'            //0-商城购买；1-抽奖；2-吧皮肤
'num'                   //购买数量  只做记录props_order 用
'record_scores'         //记录到props_order中的消费T豆，如果没有record_scores=props_scores
'to_ucenter'            //0-不对帐 ;1-对账到user
'order_status'          //0-表示失败或者废弃订单 1-记录props_order的status成功（1），2-记录到props_order的status待处理（2）
'reduce_type'           //扣减类型 0 - 按比例扣减  1 - 指定money、other扣减  
'money_cost'            //扣减充值豆reduce_type =1 时填写
'other_cost'            //扣减活动豆reduce_type =1 时填写
'ignore_order'          //0 - 记录props_order(默认)  1 - 不记录props_order
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用reduceUserScoresOrder前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'ext'                   //表props_order 的扩展字段
'record_str_ext'        //表tdou_record 的字符串扩展字段
'record_int_ext'        //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$props_scores.$order_id.$auth_key);  $auth_key 分配 props_id时附带</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 3600    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 2400    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    'ignore_order' =&gt; 1        //是否不记录订单 默认0-记录订单   1-不记录订单
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'reduce_type' =&gt; 1,        //扣减类型 0 - 通用扣减方式（默认）  1 - 指定money、other扣减 
    'money_cost' =&gt; 4000,      //指定扣减充值豆4000
    'other_cost' =&gt; 6000,      //指定扣减活动豆6000
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><h4 id="-">按场景介绍使用规则</h4>
<p><em>1. 扣减abc用户10000T豆，并记录订单</em></p>
<code class="doc-code ng-hide" data-mode="undefined">'user_id'               //用户ID
'props_scores'          //消耗总T豆,
'props_id'              //道具id/服务ID，PM分配
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'props_name'            //道具名称,
'order_type'            //0-商城购买；1-抽奖；2-吧皮肤
'num'                   //购买数量  只做记录props_order 用
'record_scores'         //记录到props_order中的消费T豆，如果没有record_scores=props_scores
'to_ucenter'            //0-不对帐 ;1-对账到user
'order_status'          //0-表示失败或者废弃订单 1-记录props_order的status成功（1），2-记录到props_order的status待处理（2）
'reduce_type'           //扣减类型 0 - 按比例扣减  1 - 指定money、other扣减  
'money_cost'            //扣减充值豆reduce_type =1 时填写
'other_cost'            //扣减活动豆reduce_type =1 时填写
'ignore_order'          //0 - 记录props_order(默认)  1 - 不记录props_order
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用reduceUserScoresOrder前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'ext'                   //表props_order 的扩展字段
'record_str_ext'        //表tdou_record 的字符串扩展字段
'record_int_ext'        //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$props_scores.$order_id.$auth_key);  $auth_key 分配 props_id时附带</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 3600    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 2400    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    'ignore_order' =&gt; 1        //是否不记录订单 默认0-记录订单   1-不记录订单
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'reduce_type' =&gt; 1,        //扣减类型 0 - 通用扣减方式（默认）  1 - 指定money、other扣减 
    'money_cost' =&gt; 4000,      //指定扣减充值豆4000
    'other_cost' =&gt; 6000,      //指定扣减活动豆6000
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><p><em>2.扣减abc用户10000T豆，只记录60%T豆的订单</em></p>
<code class="doc-code ng-hide" data-mode="undefined">'user_id'               //用户ID
'props_scores'          //消耗总T豆,
'props_id'              //道具id/服务ID，PM分配
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'props_name'            //道具名称,
'order_type'            //0-商城购买；1-抽奖；2-吧皮肤
'num'                   //购买数量  只做记录props_order 用
'record_scores'         //记录到props_order中的消费T豆，如果没有record_scores=props_scores
'to_ucenter'            //0-不对帐 ;1-对账到user
'order_status'          //0-表示失败或者废弃订单 1-记录props_order的status成功（1），2-记录到props_order的status待处理（2）
'reduce_type'           //扣减类型 0 - 按比例扣减  1 - 指定money、other扣减  
'money_cost'            //扣减充值豆reduce_type =1 时填写
'other_cost'            //扣减活动豆reduce_type =1 时填写
'ignore_order'          //0 - 记录props_order(默认)  1 - 不记录props_order
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用reduceUserScoresOrder前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'ext'                   //表props_order 的扩展字段
'record_str_ext'        //表tdou_record 的字符串扩展字段
'record_int_ext'        //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$props_scores.$order_id.$auth_key);  $auth_key 分配 props_id时附带</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 3600    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 2400    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    'ignore_order' =&gt; 1        //是否不记录订单 默认0-记录订单   1-不记录订单
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'reduce_type' =&gt; 1,        //扣减类型 0 - 通用扣减方式（默认）  1 - 指定money、other扣减 
    'money_cost' =&gt; 4000,      //指定扣减充值豆4000
    'other_cost' =&gt; 6000,      //指定扣减活动豆6000
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><p><em>3.扣减abc用户10000T豆，不记录订单</em></p>
<code class="doc-code ng-hide" data-mode="undefined">'user_id'               //用户ID
'props_scores'          //消耗总T豆,
'props_id'              //道具id/服务ID，PM分配
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'props_name'            //道具名称,
'order_type'            //0-商城购买；1-抽奖；2-吧皮肤
'num'                   //购买数量  只做记录props_order 用
'record_scores'         //记录到props_order中的消费T豆，如果没有record_scores=props_scores
'to_ucenter'            //0-不对帐 ;1-对账到user
'order_status'          //0-表示失败或者废弃订单 1-记录props_order的status成功（1），2-记录到props_order的status待处理（2）
'reduce_type'           //扣减类型 0 - 按比例扣减  1 - 指定money、other扣减  
'money_cost'            //扣减充值豆reduce_type =1 时填写
'other_cost'            //扣减活动豆reduce_type =1 时填写
'ignore_order'          //0 - 记录props_order(默认)  1 - 不记录props_order
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用reduceUserScoresOrder前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'ext'                   //表props_order 的扩展字段
'record_str_ext'        //表tdou_record 的字符串扩展字段
'record_int_ext'        //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$props_scores.$order_id.$auth_key);  $auth_key 分配 props_id时附带</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 3600    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 2400    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    'ignore_order' =&gt; 1        //是否不记录订单 默认0-记录订单   1-不记录订单
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'reduce_type' =&gt; 1,        //扣减类型 0 - 通用扣减方式（默认）  1 - 指定money、other扣减 
    'money_cost' =&gt; 4000,      //指定扣减充值豆4000
    'other_cost' =&gt; 6000,      //指定扣减活动豆6000
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><p><em>4.扣减abc用户10000T豆，指定扣减money、other豆，记录订单</em></p>
<code class="doc-code ng-hide" data-mode="undefined">'user_id'               //用户ID
'props_scores'          //消耗总T豆,
'props_id'              //道具id/服务ID，PM分配
'order_id'              //订单ID  基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'props_name'            //道具名称,
'order_type'            //0-商城购买；1-抽奖；2-吧皮肤
'num'                   //购买数量  只做记录props_order 用
'record_scores'         //记录到props_order中的消费T豆，如果没有record_scores=props_scores
'to_ucenter'            //0-不对帐 ;1-对账到user
'order_status'          //0-表示失败或者废弃订单 1-记录props_order的status成功（1），2-记录到props_order的status待处理（2）
'reduce_type'           //扣减类型 0 - 按比例扣减  1 - 指定money、other扣减  
'money_cost'            //扣减充值豆reduce_type =1 时填写
'other_cost'            //扣减活动豆reduce_type =1 时填写
'ignore_order'          //0 - 记录props_order(默认)  1 - 不记录props_order
'ueg_feature'           //调用ueg接口扣返回的特征串，以后调用reduceUserScoresOrder前必须调用ueg接口。
'no_trans'              //0 - 开启事务（默认）  1 - 不开启事务，一般由外层开启事务
'ext'                   //表props_order 的扩展字段
'record_str_ext'        //表tdou_record 的字符串扩展字段
'record_int_ext'        //表tdou_record 的整形扩展字段
'db'                    //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
'sign'                  //签名 Tieba_Service::call 调用时使用   MD5($user_id.$props_id.$props_scores.$order_id.$auth_key);  $auth_key 分配 props_id时附带</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    //'db' =&gt; $db,             //数据库操作句柄，如果外部开启数据库连接，将外部的数据库句柄赋值到'db'
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'record_scores' =&gt; 6000,   //需要在订单中记录多少T豆，由此参数传进来
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
 );
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 3600    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 2400    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
    'ignore_order' =&gt; 1        //是否不记录订单 默认0-记录订单   1-不记录订单
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><code class="doc-code ng-hide" data-mode="undefined">$arrInput = array(
    'user_id' =&gt; 1496,
    'props_scores' =&gt; 10000,   //扣减用户T豆数
    'reduce_type' =&gt; 1,        //扣减类型 0 - 通用扣减方式（默认）  1 - 指定money、other扣减 
    'money_cost' =&gt; 4000,      //指定扣减充值豆4000
    'other_cost' =&gt; 6000,      //指定扣减活动豆6000
    'props_id' =&gt; 2000020,     //业务ID   
    'props_name' =&gt; 'test',    //业务名称
    'order_type' =&gt; 0 ,        //业务类型
    'num' =&gt; 1,                //购买数量 默认1
    'to_ucenter' =&gt; 1,         //是否对账ucenter，外部如调用对账接口，此处填0
    'no_trans' =&gt; 0,           //是否开启事务，外部如已经开启事务，此处填1 
);
$ret = Service_Mall_Mall::reduceUserScoresOrder($arrInput);
print_r($ret);
//返回值
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [record] =&gt; Array       //记录到props_order表的T豆数
                (
                    [money_cost] =&gt; 6000    //记录到props_order表的充值豆
                    [fetch_cost] =&gt; 0
                    [other_cost] =&gt; 4000    //记录到props_order表的活动豆
                )
            [reduce] =&gt; Array
                (
                    [other_cost] =&gt; 4000    //扣减活动豆
                    [money_cost] =&gt; 6000    //扣减充值豆
                    [fetch_cost] =&gt; 0
                )
            [left_scores_info] =&gt; Array     //用户剩余T豆情况
                (
                    [scores_total] =&gt; 4990000
                    [scores_money] =&gt; 2994000
                    [scores_other] =&gt; 1996000
                    [scores_fetch] =&gt; 0
                )
            [order_id] =&gt; 20000108418684714481128951413685200
        )
    [ie] =&gt; utf-8
)</code><h4 id="-">错误码</h4>
<div class="ng-scope"><div class="block-callout block-show-callout  type-info"><ul>
<li>210009   ERR_PARAM_ERROR              参数错误</li>
<li>210006   ERR_DB_QUERY_FAIL            数据库错误</li>
<li>2270005 ERR_SCORE_NOT_ENOUGH   T豆不足</li>
</ul>
</div></div>