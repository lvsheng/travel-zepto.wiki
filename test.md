
                                                        <h4 id="-">名称来源</h4>
<div class="ng-scope"><div class="block-callout block-show-callout  type-info"><p>Tyche，希腊宗教中的命运女神，后来混同於罗马的福尔图娜；她往往随意把好运和恶运分配给人。<br>—— 来源<a href="http://www.bing.com/knows/%E5%A0%A4%E5%96%80?mkt=zh-cn">必应网典</a></p>
</div></div><h4 id="-">功能描述</h4>
<ul>
<li>奖品分为实物奖品和虚拟奖品两种(兑换码)</li>
</ul>
<h4 id="-">功能限制</h4>
<ul>
<li>一次新建抽奖，初始虚拟奖品码数量不能超过10000. 多于10000可以采用追加奖品码方式。</li>
<li>在参与人数很高且中奖概率很高的情况下，后端可能难以承受。</li>
</ul>
<h4 id="-">接入方式</h4>
<p>请参考<a href="http://gitlab.baidu.com/tieba_pc_tech/general-platform-doc/blob/master/core/permission.md">产品接入方式</a></p>
<h4 id="-">依赖关系</h4>
<ul>
<li><a href="http://gitlab.baidu.com/tieba_pc_tech/general-platform-doc/blob/master/components/exkey.md">exkey</a></li>
</ul>
<h4 id="-">存储模型</h4>
<ul>
<li>MySQL: 抽奖信息</li>
<li>Redis: 奖品信息</li>
<li>Memcache: 接口Cache</li>
</ul>
<h4 id="-">接口描述</h4>
<ul>
<li><p>添加抽奖</p>
<p>  createAwardAct</p>
</li>
<li><p>修改抽奖信息</p>
<p>  modifyAwardAct</p>
</li>
<li><p>获取抽奖信息</p>
<p>  getAwardAct</p>
</li>
<li><p>增加用户机会</p>
<p>  addUserChance</p>
</li>
<li><p>获取用户机会</p>
<p>  getUserChance</p>
</li>
<li><p>获取用户获奖信息</p>
<p>  getUserAward</p>
</li>
<li><p>修改用户信息</p>
<p>  modifyUserInfo</p>
</li>
<li><p>进行抽奖</p>
<p>  tryLuck</p>
</li>
</ul>
                                                    
                                                    