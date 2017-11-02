1. Code Style配置问题  

	很多用户提出希望能够提供一份统一的Code Style配置，但通过Eclipse、IDEA自己的配置无法做到两个平台完全统一。在各种取舍的情况下仍然会有几个不同点，如下：
	* 分号，IDEA设置的After Semicolon 会对for所有分号后面加空格，Eclipse 设置insert space after Semicolon in for则不会
	* 缩进策略不一致，如方法调用折行后的缩进
	* 类注释 IDEA会对描述进行缩进，Eclipse有配置项，但是同时对方法、类注释生效
	
	解决办法有两个：
 
 	1. 提供一份Eclipse的配置，IDEA端使用Eclipse Code Formatter之类的插件来做到格式化统一。但对于IDEA用户不够友好，也不够灵活。
 	2. 提供类似Google Code Format插件的功能，这个目前暂时还未做支持，感兴趣的同学可以联系我们。
2. Eclipse性能问题

	目前现象是部分用户扫描完成后CPU保持在100%，经久不下。经过排查，此时堆栈信息并没有插件代码运行，GC正常，暂时没有定位到最终原因，继续排查中。
	
3. Eclipse体验优化

   目前已经有Eclipse方面的专家加入进来，各方面的优化、改进事项都在规划中，非常欢迎大家提出自己的宝贵意见或者加入进来。
   
4. eclipse-plugin、idea-plugin和p3c-pmd三个工程之间的关系
   * p3c-pmd提供大部分规则实现，基于PMD框架开发，所以如果想实现自己的规则，可以先看看PMD相关文档
   * eclipse-plugin依赖p3c-pmd的实现，并且实现了4条需要跨文件扫描的规则
   * IDEA月eclipse类似，也是依赖p3c-pmd的实现同时实现了4条需要跨文件扫描的规则

