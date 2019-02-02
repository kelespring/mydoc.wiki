基于token认证方式的心得
===========
# 为什么用token
1. 客户端对cookies不友好，无法使用基于cookies的会话管理模式
2. 防止csrf（伪造客户端请求，携带cookies访问服务器）
# 基于token认证系统的流程
## 一般情况下的token机制
客户端请求登录接口，服务端认证成功以后返回token在cookies和header中
客户端携带token（header中或者携带cookies）,服务器检查header和cookies中是否有token，验证token是否过期，验证token正确性，并更新token的有效期。
## 记住密码+token模式（适用手机APP场景，N天有效）

