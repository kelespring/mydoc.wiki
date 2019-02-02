# 为什么用token
1. 客户端对cookies不友好，无法使用基于cookies的会话管理模式
2. 防止csrf（伪造客户端请求，携带cookies访问服务器）
# 基于token认证系统的流程
## 一般情况下的token机制
客户端请求登录接口，服务端认证成功以后返回token在cookies和header中
客户端携带token（header中或者携带cookies）,服务器检查header和cookies中是否有token，验证token是否过期，验证token正确性，并更新token的有效期。
## 记住密码+token模式（适用手机APP场景，N天有效）
客户端请求登录接口，服务器认证成功后返回token+refreshToken（有效期N天）
客户端请求接口，服务器发现token过期，服务器检查是否携带fefreshToken，检查refreshToken是否过期，如果没过期就重新生成一个token放入cookies和header中返回，前台收到后更新本地的token。如果refreshToken过期了就返回认证失败！
客户端修改密码或者退出登录，清理缓存中的token，并清理数据库中的refreshToken
问题1：
当token过期时，客户端很多个接口调用服务器（并发量大）会生成重复的token，解决办法：
生成token之前加分布式锁（锁住当前用户的KEY）
```
generationToken(){
  lock(userId){
       if(当前用户token不存在){
          生成token
       }
  }
}
```