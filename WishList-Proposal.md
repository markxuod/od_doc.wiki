
| Version | Date | Author(s) | Notes |
| --- | --- | --- | --- |
| v1.0 | 2017/08/21 | Mark | 初稿 |
| v1.1 | 2017/08/22 | Mark | 补充#4待定问题 |
| v1.2 | 2017/08/23 | Mark | 确认退款到账户里 |


## 1. WishList简单介绍

> WIshList是电商和夺宝的结合，通过他人的帮助来实现低价购物

## 2. 产品业务流程

1. 业务解释

	- 发起团购人：选择商品，拉朋友帮助砍价，发起团购
	 
	- 参与团购人：\$1起帮助发起人团购，\$1即是有夺宝的1个份额，中奖的团购人

	- 发起份数：发起份数越多，则价格越低。例如发起2台iPhone的团购，则发起人则可支付1/2的价格获得一台iPhone

	- 团购成功：
		
		1. 团购发起人必定获得商品

		2. 参与团购人抽奖，中奖者将获得团购剩余数量的商品

	- 团购失败：在指定的时间内，没有拉满剩余的份数

		1. 原金额退款给团购发起人和参与团购人

		2. 退货至账号里

		3. 若用户需要提现，则等用户来联系我们

2. 业务流程图

	> http://oank2tr1f.bkt.clouddn.com/20170824150356878037761.png
	
	 ![](http://oank2tr1f.bkt.clouddn.com/20170824150356878037761.png)

	
## 3. 产品原型

> http://oank2tr1f.bkt.clouddn.com/20170824150356951679837.png

![](http://oank2tr1f.bkt.clouddn.com/20170824150356951679837.png?imageView2/2/w/1000)



## 4. 待定问题

1. 退款是退回至账户还是原支付方式（Paypal或者信用卡）

	- Paypal的全额退款会收取固定的费用，即$0.3一笔。
		
	- 参考1 https://www.paypal.com/hk/selfhelp/article/When-I-issue-a-refund,-are-the-transaction-fees-returned-FAQ1252
	
	- 参考2 https://www.paypal-community.com/t5/Fees-Archive/A-30-Cent-Refund-Fee/td-p/129848/page/2
	
	- 退回到原账户，引导去买其他小商品
	
2. 新用户首次使用是引导参与团购还是引导发起团购（先引导参与团购）

3. 被邀请的好友（团购参与人），是否需要下载App来参与团购（建议在WEB完成支付，再引导下周App）

## 5. 注意问题

1. 机器人参与数量

	- 一个N份的团购，机器人参与的不得超过N-1份的总价
	
		> 例如发起了一个单价X元，共Y份的团购，机器人参与的总份数不大于(Y-1)*X

	