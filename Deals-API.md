Account on sqoot: pwu1024@gmail.com/snap415

登录后，可以找到public key 和 private key,public key 用于api call

deals api:

http://docs.sqoot.com/v2/deals.html

我们search的方法是：
1. 由tax events产生search的关键词
2. 关键词作为query里category的参数来搜索deal

在测试阶段，我们可以使用一系列固定关键词，比如"car wash" "office desk" "oil change" 先完成api的测试，集成和显示。然后再和tax events链接来动态提供关键词

