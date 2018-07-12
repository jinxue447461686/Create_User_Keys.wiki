Welcome to the API-FAQ wiki!

# 经常断线或者丢数据

* 请使用日本云服务器

# 签名失败

* 检查key是否有效，是否复制正确，是否有ip白名单
* 检查时间戳是否是UTC时间
* 检查参数是否按字母排序
* 检查编码
* 检查签名是否有base64编码
* 检查url的签名字段是否有url编码
* 检查get是否以表单方式提交
* 检查post的url是否带着签名字段，post的数据格式是否是json格式

# 返回login-required

* 检查accountid是否是由accounts接口返回的，而不是填的uid
* 检查是否POST请求是否把业务参数也计算进签名
* 检查GET请求是否将参数按照ASCII码表顺序排序

# 返回gateway-inter-error

* 检查POST请求是否在header中声明 Content-Type:application/json 

# 拿到订单号却找不到该订单

* 使用了两步下单老接口，请换用新接口[REST API REFERENCE](https://github.com/huobiapi/API-FAQ/wiki/Home/_edit)‘POST /v1/order/orders/place 下单’

# 签名偶尔校验失败

* 最后的签名结果没有进行URI编码

# 使用OpenSSL工具生成密钥

请参照[使用OpenSSL工具生成密钥](https://github.com/huobiapi/API-FAQ/wiki/Create_User_Keys)