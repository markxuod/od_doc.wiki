

| Version | Date | Author(s) | Notes |
| --- | --- | --- | --- |
| v1.0 | 2017/08/21 | Mark | 初稿 |
| v1.1 | 2017/08/22 | Mark | 增加#10 完善用户信息/ #11机器人控制 |
| v1.2 | 2017/08/23 | Mark | 增加直接兑换功能 |


* [1\. 背景](#1-%E8%83%8C%E6%99%AF)
* [2\. 参考竞品](#2-%E5%8F%82%E8%80%83%E7%AB%9E%E5%93%81)
  * [1\. appKarma](#1-appkarma)
  * [2\. AppBounty](#2-appbounty)
  * [3\. Cash for Apps](#3-cash-for-apps)
  * [4\. Lucky Day](#4-lucky-day)
* [3\. 产品变更](#3-%E4%BA%A7%E5%93%81%E5%8F%98%E6%9B%B4)
  * [1\. 增加广告SDK](#1-%E5%A2%9E%E5%8A%A0%E5%B9%BF%E5%91%8Asdk)
  * [2\. 增加积分体系](#2-%E5%A2%9E%E5%8A%A0%E7%A7%AF%E5%88%86%E4%BD%93%E7%B3%BB)
  * [3\. 取消充值](#3-%E5%8F%96%E6%B6%88%E5%85%85%E5%80%BC)
  * [4\. 商品](#4-%E5%95%86%E5%93%81)
  * [5\. 取消份数选择](#5-%E5%8F%96%E6%B6%88%E4%BB%BD%E6%95%B0%E9%80%89%E6%8B%A9)
  * [6\. 购买份数限制](#6-%E8%B4%AD%E4%B9%B0%E4%BB%BD%E6%95%B0%E9%99%90%E5%88%B6)
  * [7\. 活动列表](#7-%E6%B4%BB%E5%8A%A8%E5%88%97%E8%A1%A8)
  * [8\. 增加签到任务](#8-%E5%A2%9E%E5%8A%A0%E7%AD%BE%E5%88%B0%E4%BB%BB%E5%8A%A1)
  * [9\. 增加邀请好友功能（低优先级）](#9-%E5%A2%9E%E5%8A%A0%E9%82%80%E8%AF%B7%E5%A5%BD%E5%8F%8B%E5%8A%9F%E8%83%BD%E4%BD%8E%E4%BC%98%E5%85%88%E7%BA%A7)
  * [10\. 引导完善用户信息](#10-%E5%BC%95%E5%AF%BC%E5%AE%8C%E5%96%84%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF)


## 1. 背景

> One Dollar Get因涉嫌赌博而被Google Play下架，现在需要将产品改为允许的积分墙类型，即用户通过完成任务来参与夺宝。


## 2. 参考竞品

### 1. appKarma

> https://play.google.com/store/apps/details?id=com.appkarma.app&hl=en
		 
![-w400](http://oank2tr1f.bkt.clouddn.com/15033033929387.jpg?imageView2/2/h/300)

### 2. AppBounty


> https://play.google.com/store/apps/details?id=net.appbounty.android&hl=en
		 

![-w200](http://oank2tr1f.bkt.clouddn.com/15033036348080.jpg?imageView2/2/h/300)

	



### 3. Cash for Apps

> https://play.google.com/store/apps/details?id=com.mobvantage.CashForApps&hl=en

![-w400](http://oank2tr1f.bkt.clouddn.com/15033033117434.jpg?imageView2/2/h/300)

### 4. Lucky Day

> https://play.google.com/store/apps/details?id=com.luckyday.app&hl=en


![-w200](http://oank2tr1f.bkt.clouddn.com/15033038581337.jpg?imageView2/2/h/300)





## 3. 产品变更
 
### 1. 增加广告SDK

- 用户通过完成广告任务（看视频、填写问卷、下载App等）来获得积分

- 用户完成1个任务即可获得X积分，X根据广告主的报价决定

### 2. 增加积分体系

- 完成指定任务则可获得积分

- 1000积分 = 1 coin

- 1coin价值1美金

### 3. 取消充值

- 用户不再通过充值来购买夺宝的份数

### 4. 商品

- 由于用户完成1次任务只获得1个coins，商品改为\$5 / \$10 / \$20 / \$50 为主的小额商品

- 可放iPhone等一些大额商品作为宣传包装使用

### 5. 取消份数选择

- 用户点击购买时，若余额不足，则自动弹出广告，用户完成一次广告任务，则成功参与1份
	
- 若余额充足，则成功参与1份

- 增加直接兑换

![-w200](http://oank2tr1f.bkt.clouddn.com/15034846411920.png?imageView2/2/h/500)  ![-w200](http://oank2tr1f.bkt.clouddn.com/15034846344773.png?imageView2/2/h/500)   

### 6. 购买份数限制

- 由于商品金额较小，用户容易通过多次完成任务来获得商品

- 单个用户参与当期的份数，不大于50%

- 机器人至少参与30%的份数，通过此操作来保证利润

	
### 7. 活动列表

- 下线充值相关活动（首次充值、大额充值、24h内连续充值）

- 活动列表增加广告墙，下载App即可获得对应的Coin


### 8. 增加签到任务

- 登录App则自动签到

- 签到赠送积分比例

	| 连续登录天数 | 当天赠送积分 |
	| --- | --- |
	| 1 | 50 |
	| 2 | 100 |
	| 3 | 150 |
	| 4 | 200 |
	| 5 | 250 |
	| 6 | 300 |
	| 7 | 500 |
	
- 1000积分 = 1个Coin

### 9. 增加邀请好友功能（低优先级）


- 用户通过发送邀请码，被邀请用户输入校验后，邀请人和被邀请人均获得100积分

- 增加分享组件，可分享至Facebook/Twitter/Whatsapp

- 产品原型
	
	![](http://oank2tr1f.bkt.clouddn.com/20170822150337031685712.png)


### 10. 引导完善用户信息

- 引导完善信息，并赠送500积分


	








