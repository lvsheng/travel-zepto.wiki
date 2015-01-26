# 第三方增加T豆service接口
<h3 id="-">作用说明</h3>
<p>当第三方需要给用户加T豆的时候使用，但加T豆数不得超过第三方T豆帐户中T豆总数。</p>
<h3 id="-">参数说明：</h3>

```php
'user_id'   // 用户id
'open_id'   // 调用基础库获取 Tieba_Openapi::api_encode_uid($user_id);
'tdou_num'  // 增加T豆数
'scene_id'  // 场景ID
'appid'     // 内部使用写 100000
'order_id'  // 订单ID ： 基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
'tb_timestamp'    //  时间戳 10位unix时间戳，精确到秒
'tb_sign'        //签名  md5(open_id=$open_id&amp;order_id=$order_id&amp;scene_id=$scene_id&amp;tb_timestamp=$time&amp;tdou_num=$score&amp;$auth_key) $auth_key:分配scene_id时附带
```
<h4 id="-">按场景介绍使用规则</h4>
<p><em>1.给用户abc增加10T豆</em></p>

```php
$arrInput = array(
    'user_id' =&gt; 1496,
    'open_id' =&gt; Tieba_Openapi::api_encode_uid(1496);
    'tdou_num' =&gt; 10,   //扣减用户T豆数
    'scene_id' =&gt; 2000046,     //业务ID   
    'appid'    =&gt; 100000,      // 内部使用写 100000
    'props_name' =&gt; 'test',    //业务名称
    'order_id' =&gt; '20000461417313268',              //订单ID ： 基础库生成  Tbmall_Open_Order::genPropsOrderId($user_id,$scene_id)
    'tb_timestamp' =&gt; '1408521078',          //时间戳 10位unix时间戳，精确到秒
    'tb_sign' =&gt; '121400260d04cf3acbf11e43bda036c3'   //签名  md5(open_id=$open_id&amp;order_id=$order_id&amp;scene_id=$scene_id&amp;tb_timestamp=$time&amp;tdou_num=$score&amp;$auth_key) $auth_key:分配scene_id时附带
);
//$ret = Service_Mall_Mall::addScoresFromPool($arrInput); 商城内部使用
$ret = Tieba_Service::call('tbmall', 'addScoresFromPool', $arrInput, NULL, NULL, 'post', 'php', 'utf-8');
print_r($ret);
//返回值：
Array
(
    [errno] =&gt; 0
    [errmsg] =&gt; success
    [data] =&gt; Array
        (
            [retmsg] =&gt; success
            [left_pool_tdou] =&gt; 50 //T豆池余额
            [order_id] =&gt; 20000461417313268
            [scene_id] =&gt; 2000046
            [open_id] =&gt; 84186847
            [tdou_num] =&gt; 10
        )
    [ie] =&gt; utf-8
)
```
<h4 id="-">错误码</h4>
<div class="ng-scope"><div class="block-callout block-show-callout  type-info"><ul>
<li>210009 ERR_PARAM_ERROR  参数错误</li>
<li>210006 ERR_DB_QUERY_FAIL 数据库错误</li>
<li>2270005 ERR_SCORE_NOT_ENOUGH T豆不足</li>
<li>2270031 ERR_TBMALL_ORDER_ALREADY_EXIST 订单已存在</li>
</ul>
</div></div>