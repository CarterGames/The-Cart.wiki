![CachedRef](https://user-images.githubusercontent.com/33253710/169390040-245749b6-d08c-4373-a754-4c1461bac0f9.jpg)

<p align=center>A modular class to handle caching references of any class or object.</p>

## Namespace
<code>Erissa.ModularComponents</code>

# Summary
This is a class, so you use it as you'd expect with a normal custom class. The class need to be initialised via the constructor for it to function. While it can be setup using the <code>SetGetAction(Func<T> action)</code> method, it will not try to get the cached value until the value is first used in your project. 

## Definition
![CachedRef-0](https://user-images.githubusercontent.com/33253710/169392509-538dfff3-af71-4ccf-a6a7-6599b00ba7d3.png)

## Initialise
The constructor takes a <code>Func</code> to let the system reference the value for you. This can be anything like <code>GetComponent</code>, <code>FindObjectOfType</code> or any other method that returns the tyoe you are caching.  

![CachedRef-1](https://user-images.githubusercontent.com/33253710/169392653-87d77564-6def-4160-a88a-9caedce3f179.png)

## Usage
To access the cached value, you can use the property <code>Value</code> or via the implicit operator. 

![CachedRef-2](https://user-images.githubusercontent.com/33253710/169392668-411f88a6-35c4-4d3a-901d-3c19866147b6.png)

![CachedRef-3](https://user-images.githubusercontent.com/33253710/169394646-81b7b83c-04ed-4060-812f-3a716573c0fe.png)