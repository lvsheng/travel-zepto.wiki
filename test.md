# UEG T豆控制接口
<h4 id="-">接口说明</h4>
<ol>
<li>Ueg强制要求T豆消费行为必须调用ueg的事前控制策略。</li>
<li>Ueg会根据props_id做策略,具体策略由PM定制。
<img src="http://wiki.baidu.com/download/attachments/42755865/image2014-11-10%2011%3A54%3A36.png?version=1&amp;modificationDate=1415591676000&amp;api=v2" width="550px"></li>
</ol>
<h4 id="-">具体操作流程</h4>

```php
  1. ui中调用ueg事前策略接口（已经封装到tbmall基础库）
  2. ueg接口会返回ueg_feature 参数，把ueg_feature传入到商城扣减T豆接口中。
  3. 商城减T豆相关接口强制验证ueg_feature 参数，验证成功才会执行扣减T豆操作。
```
<h3 id="-">代码示例</h3>
<p><em>1. ui中加入如下代码    </em></p>

```php
    $appUegInput = array(
        'user_id'=&gt;$user_id,
        'props_id'=&gt; $props_id,
        'scores' =&gt; $intScores,//本次消费T豆数 ，基本准确即可，可以让FE同学同前端传入，
        'user_name' =&gt; $this-&gt;_arrUserInfo['user_name_utf8'],
        );
    $retUeg = Tbmall_Ueg_Tdou::reduceTdou($appUegInput);
    $ueg_feature = $retUeg['data']['ueg_feature'];
    Bingo_Log::pushNotice('UEGCHECK', $retUeg['no']);
    if ($retUeg['no'] !== Tieba_Errcode::ERR_SUCCESS){
        throw new Util_Exception("ueg error!",$retUeg['no']，$retUeg['data']);
    }

    //在异常抛出部分
    catch(Util_Exception $e){
            Bingo_Log::warning( "errno=".$e-&gt;getCode() ." msg=".$e-&gt;getMessage() );
            $this-&gt;_jsonRet($e-&gt;getCode(), $e-&gt;getMessage() ,$e-&gt;getData());  //此处增加一个参数 $e-&gt;getData();
    }
```
<p><em>2. 调用service示例</em></p>

```php
    $arrReduceInput = array(
            'user_id' =&gt; $intUserId,
            'props_scores' =&gt; $intScores,
            'props_id' =&gt; self::PROPS_LOTTERY_DRAW,
            'props_name' =&gt;  '大转盘抽奖资格',
            'order_type' =&gt; Service_Libs_Define::BUY_ORDER_TYPE_LOTTERY,
            'ueg_feature' =&gt; $ueg_feature,
    );
    $arrReduceRet = Service_Mall_Mall::reduceUserScoresOrder($arrReduceInput);
    if ( $arrReduceRet['errno'] !== Tieba_Errcode::ERR_SUCCESS) {
        return self::_errRet($arrReduceRet['errno']);
    }
```
<h4 id="-">错误码</h4>
<div class="ng-scope"><div class="block-callout block-show-callout  type-info"><ul>
<li>ERR_CHECK_MOBILE_VCODE 2270042 出手机验证码</li>
<li>ERR_MUST_BIND_MOBILE 2270041 强制绑定手机 </li>
<li>ERR_SUGGEST_BIND_MOBILE 2270040 建议绑定手机</li>
<li>ERR_NVOTE_NEED_VCODE 2150040 出九宫格验证码</li>
<li>ERR_FORBID_OPERATION 2270018 出支付密码</li>
<li>ERR_MUST_BIND_PAY_PASS 2270066 强制绑定支付密码</li>
</ul>
</div></div>