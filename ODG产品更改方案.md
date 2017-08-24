<br>

<table>
<thead>
<tr>
<th>Version</th>
<th>Date</th>
<th>Author(s)</th>
<th>Notes</th>
</tr>
</thead>

<tbody>
<tr>
<td>v1.0</td>
<td>2017/08/21</td>
<td>Mark</td>
<td>初稿</td>
</tr>
<tr>
<td>v1.1</td>
<td>2017/08/22</td>
<td>Mark</td>
<td>增加#10 完善用户信息/ #11机器人控制</td>
</tr>
<tr>
<td>v1.2</td>
<td>2017/08/23</td>
<td>Mark</td>
<td>增加直接兑换功能</td>
</tr>
</tbody>
</table>

<ul>
<li>
<a href="#toc_0">ODG产品更改方案</a>
<ul>
<li>
<a href="#toc_1">1. 背景</a>
</li>
<li>
<a href="#toc_2">2. 参考竞品</a>
<ul>
<li>
<a href="#toc_3">1. appKarma</a>
</li>
<li>
<a href="#toc_4">2. AppBounty</a>
</li>
<li>
<a href="#toc_5">3. Cash for Apps</a>
</li>
<li>
<a href="#toc_6">4. Lucky Day</a>
</li>
</ul>
</li>
<li>
<a href="#toc_7">3. 产品变更</a>
<ul>
<li>
<a href="#toc_8">1. 增加广告SDK</a>
</li>
<li>
<a href="#toc_9">2. 增加积分体系</a>
</li>
<li>
<a href="#toc_10">3. 取消充值</a>
</li>
<li>
<a href="#toc_11">4. 商品</a>
</li>
<li>
<a href="#toc_12">5. 取消份数选择</a>
</li>
<li>
<a href="#toc_13">6. 购买份数限制</a>
</li>
<li>
<a href="#toc_14">7. 活动列表</a>
</li>
<li>
<a href="#toc_15">8. 增加签到任务</a>
</li>
<li>
<a href="#toc_16">9. 增加邀请好友功能（低优先级）</a>
</li>
<li>
<a href="#toc_17">10. 引导完善用户信息</a>
</li>
<li>
<a href="#toc_18">11. 机器人控制</a>
</li>
</ul>
</li>
</ul>
</li>
</ul>


<h2 id="toc_1">1. 背景</h2>

<blockquote>
<p>One Dollar Get因涉嫌赌博而被Google Play下架，现在需要将产品改为允许的积分墙类型，即用户通过完成任务来参与夺宝。</p>
</blockquote>

<h2 id="toc_2">2. 参考竞品</h2>

<h3 id="toc_3">1. appKarma</h3>

<blockquote>
<p><a href="https://play.google.com/store/apps/details?id=com.appkarma.app&amp;hl=en">https://play.google.com/store/apps/details?id=com.appkarma.app&amp;hl=en</a></p>
</blockquote>

<p><img src="http://oank2tr1f.bkt.clouddn.com/15033033929387.jpg" alt="" style="width:400px;"/></p>

<h3 id="toc_4">2. AppBounty</h3>

<blockquote>
<p><a href="https://play.google.com/store/apps/details?id=net.appbounty.android&amp;hl=en">https://play.google.com/store/apps/details?id=net.appbounty.android&amp;hl=en</a></p>
</blockquote>

<p><img src="http://oank2tr1f.bkt.clouddn.com/15033036348080.jpg" alt="" style="width:200px;"/></p>

<h3 id="toc_5">3. Cash for Apps</h3>

<blockquote>
<p><a href="https://play.google.com/store/apps/details?id=com.mobvantage.CashForApps&amp;hl=en">https://play.google.com/store/apps/details?id=com.mobvantage.CashForApps&amp;hl=en</a></p>
</blockquote>

<p><img src="http://oank2tr1f.bkt.clouddn.com/15033033117434.jpg" alt="" style="width:400px;"/></p>

<h3 id="toc_6">4. Lucky Day</h3>

<blockquote>
<p><a href="https://play.google.com/store/apps/details?id=com.luckyday.app&amp;hl=en">https://play.google.com/store/apps/details?id=com.luckyday.app&amp;hl=en</a></p>
</blockquote>

<p><img src="http://oank2tr1f.bkt.clouddn.com/15033038581337.jpg" alt="" style="width:200px;"/></p>

<h2 id="toc_7">3. 产品变更</h2>

<h3 id="toc_8">1. 增加广告SDK</h3>

<ul>
<li><p>用户通过完成广告任务（看视频、填写问卷、下载App等）来获得积分</p></li>
<li><p>用户完成1个任务即可获得X积分，X根据广告主的报价决定</p></li>
</ul>

<h3 id="toc_9">2. 增加积分体系</h3>

<ul>
<li><p>完成指定任务则可获得积分</p></li>
<li><p>1000积分 = 1 coin</p></li>
<li><p>1coin价值1美金</p></li>
</ul>

<h3 id="toc_10">3. 取消充值</h3>

<ul>
<li>用户不再通过充值来购买夺宝的份数</li>
</ul>

<h3 id="toc_11">4. 商品</h3>

<ul>
<li><p>由于用户完成1次任务只获得1个coins，商品改为$5 / $10 / $20 / $50 为主的小额商品</p></li>
<li><p>可放iPhone等一些大额商品作为宣传包装使用</p></li>
</ul>

<h3 id="toc_12">5. 取消份数选择</h3>

<ul>
<li><p>用户点击购买时，若余额不足，则自动弹出广告，用户完成一次广告任务，则成功参与1份</p></li>
<li><p>若余额充足，则成功参与1份</p></li>
<li><p>增加直接兑换</p></li>
</ul>

<p><img src="http://oank2tr1f.bkt.clouddn.com/15034846411920.png" alt="" style="width:200px;"/>  <img src="http://oank2tr1f.bkt.clouddn.com/15034846344773.png" alt="" style="width:200px;"/>   </p>

<h3 id="toc_13">6. 购买份数限制</h3>

<ul>
<li><p>由于商品金额较小，用户容易通过多次完成任务来获得商品</p></li>
<li><p>单个用户参与当期的份数，不大于50%</p></li>
<li><p>机器人至少参与30%的份数，通过此操作来保证利润</p></li>
</ul>

<h3 id="toc_14">7. 活动列表</h3>

<ul>
<li><p>下线充值相关活动（首次充值、大额充值、24h内连续充值）</p></li>
<li><p>活动列表增加广告墙，下载App即可获得对应的Coin</p></li>
</ul>

<h3 id="toc_15">8. 增加签到任务</h3>

<ul>
<li><p>登录App则自动签到</p></li>
<li><p>签到赠送积分比例</p>

<table>
<thead>
<tr>
<th>连续登录天数</th>
<th>当天赠送积分</th>
</tr>
</thead>

<tbody>
<tr>
<td>1</td>
<td>50</td>
</tr>
<tr>
<td>2</td>
<td>100</td>
</tr>
<tr>
<td>3</td>
<td>150</td>
</tr>
<tr>
<td>4</td>
<td>200</td>
</tr>
<tr>
<td>5</td>
<td>250</td>
</tr>
<tr>
<td>6</td>
<td>300</td>
</tr>
<tr>
<td>7</td>
<td>500</td>
</tr>
</tbody>
</table></li>
<li><p>1000积分 = 1个Coin</p></li>
</ul>

<h3 id="toc_16">9. 增加邀请好友功能（低优先级）</h3>

<ul>
<li><p>用户通过发送邀请码，被邀请用户输入校验后，邀请人和被邀请人均获得100积分</p></li>
<li><p>增加分享组件，可分享至Facebook/Twitter/Whatsapp</p></li>
<li><p>产品原型</p>

<p><img src="http://oank2tr1f.bkt.clouddn.com/20170822150337031685712.png" alt=""/></p></li>
</ul>

<h3 id="toc_17">10. 引导完善用户信息</h3>

<ul>
<li>引导完善信息，并赠送500积分</li>
</ul>

<h3 id="toc_18">11. 机器人控制</h3>

<ul>
<li>机器人买的份数不大于N-1份商品的份数，N是总的商品数</li>
</ul>
