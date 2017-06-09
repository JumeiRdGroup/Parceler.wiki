欢迎使用Bundle自动注入工具**Parceler**

**Parceler**是一款用于方便的将任意类型数据方便的使用Bundle进行存取的**超轻量级**框架。

数据注入的方向是双向的。即可将任意类型数据注入到bundle中。也可以将bundle中的数据取出并转换为对应数据注入实体类中。

- 支持将任意类型的数据直接手动使用bundle进行存取，告别手动序列化传递那些不支持序列化的类型
参考[使用BundleFactory做数据注入](https://github.com/yjfnypeu/Parceler/wiki/%E4%BD%BF%E7%94%A8BundleFactory%E5%81%9A%E6%95%B0%E6%8D%AE%E6%B3%A8%E5%85%A5)

- 支持使用注解。方便的对类成员变量数据自动使用bundle进行存取。
参考[使用注解做数据注入](https://github.com/yjfnypeu/Parceler/wiki/%E4%BD%BF%E7%94%A8%E6%B3%A8%E8%A7%A3%E5%81%9A%E6%95%B0%E6%8D%AE%E6%B3%A8%E5%85%A5)

- 为了更好的使用。你应该了解一下数据转换器：[定制数据转换器](https://github.com/yjfnypeu/Parceler/wiki/%E5%AE%9A%E5%88%B6%E6%95%B0%E6%8D%AE%E8%BD%AC%E6%8D%A2%E5%99%A8)