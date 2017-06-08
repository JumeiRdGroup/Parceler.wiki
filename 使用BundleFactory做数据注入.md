Parceler提供BundleFactory类做双向数据注入功能。可通过以下api进行获取：

```java
// 此处传入Bundle对象。以供对数据进行注入操作
BundleFactory factory = Parceler.createFactory(bundle);
...
// 在操作完成之后。使用getBundle()方法获取操作后的Bundle实例。
Bundle bundle = factory.getBundle();
```

- 添加任意对象数据到Bundle：

```java
factory.put(key, value)
// 或者
factory.put(key, value, converter)
```












