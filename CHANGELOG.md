# 2.0.0

**BREAKING:** requires `dio` ^5 (`DioError` → `DioException`).

* Fix Flutter embedding messenger setup for newer engines
* Raise SDK upper bound to `<4.0.0`
* Add Android `namespace` for AGP 8

## 0.0.1

* TODO: Describe initial release.



# 0.0.4

修复response里 请求id为空的问题



# 1.0.0

修复各种bug,以及与其他拦截器混用的bug,实际项目跑通

# 1.0.1
去掉反射失败的堆栈日志打印

# 1.0.2
1.添加await,以catch住桥接层异常. 以避免导致web运行时异常抛出导致请求失败
2.去掉栈信息的打印

# 1.0.3
去掉aop 日志