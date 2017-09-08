Parceler提供BundleFactory类做数据双向存取功能。可通过以下api进行获取：

```java
// 此处传入Bundle对象。以供对数据进行注入操作
BundleFactory factory = Parceler.createFactory(bundle);
...
// 在操作完成之后。使用getBundle()方法获取操作后的Bundle实例。
Bundle bundle = factory.getBundle();
```

- 指定使用的数据转换器:[数据转换器说明](https://github.com/JumeiRdGroup/Parceler/wiki/%E5%AE%9A%E5%88%B6%E6%95%B0%E6%8D%AE%E8%BD%AC%E6%8D%A2%E5%99%A8)

```java
// 当设置为null时。则表示将会使用设置的默认转换器。
factory.setConverter(converter);
```

- 指定是否强制转换:

```java
// 指定是否强制要求后续通过
factory.setForceConvert(isForce)
```

然后即可进行对应操作。

- 添加任意对象数据到Bundle：

```java
factory.put(key, value)
```

- 从Bundle中获取出任意对象数据：

```
factory.get(key, type);
```

指定转换器的意义在于：

1. **get(key, type):**
	
	当使用get方法从bundle中取数据时。当从bundle中通过指定key取出值的类型，与指定的type类型不一致时。触发转换器converter进行数据转换。转换为指定的type类型并赋值。

2. **put(key, value)**

	当使用put方法将数据存入bundle中时。当需要放入bundle中的值value的类型不被bundle所支持时，触发转换器converter进行数据转换，转换为指定的可被bundle所支持的数据类型并放入bundle中。

### **使用说明**

```java
public class BundleFactory {
	...
	// 默认使用的数据转换器，通过Parceler.setDefaultConverter()设置。
	static Class<? extends BundleConverter> DEFAULT_CONVERTER = null;
	
       /**
	* @see put(key, value, DEFAULT_CONVERTER)
	*/
	public BundleFactory put(String key, Object value)
	
       /**
	* 将数据value使用key放入bundle:
	* 1. 当value为bundle直接支持的数据类型。则直接调用bundle.putXXX(key, value)。
	* 2. 当value为非bundle直接支持的数据类型：
	* 		先使用converter转换value为bundle所支持的数据类型. 
	* 		再将转换之后的value放入bundle。
	* 	 
	* @param key 
	* 			将数据放入bundle中所使用的key.
	* @param value 
	* 			欲放入bundle中的数据
	* @param converter 
	* 			使用的数据转换器。该转换器应该提供一个默认的空参数的构造函数
	*/
	public BundleFactory put(String key, Object value, Class<? extends BundleConverter> converter)
	
       /**
	* @see get(key, type, DEFAULT_CONVERTER)
	*/
	public <T> T get(String key, Type type)
	
       /**
	* 将bundle中对应key值的数据value取出。转换为指定的type类型数据并返回
	* 1. 当对应key的数据value与指定类型type能对应上时，直接返回
	* 2. 当对应key的数据value与指定类型type不能对应上时:先通过converter转换后。再返回。
	*/
	public <T> T get(String key, Type type, Class<? extends BundleConverter> converter)

}
```










