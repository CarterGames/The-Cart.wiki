![CachedRef](https://user-images.githubusercontent.com/33253710/177016368-76a9501d-b990-4679-9f67-58a3ebc950c5.jpg)

<p align=center>A modular class to handle caching references of any class or object.</p>

# Namespace
<code>Scarlet.ModularComponents</code>

<br>

# Summary
This is a class, so you use it as you'd expect with a normal custom class. The class need to be initialised via the constructor for it to function. While it can be setup using the <code>SetGetAction(Func)</code> method, it will not try to get the cached value until the value is first used in your project. 

<br>


## Definition
![CachedRef-0](https://user-images.githubusercontent.com/33253710/169392509-538dfff3-af71-4ccf-a6a7-6599b00ba7d3.png)

<br>


## Initialise
The constructor takes a <code>Func</code> to let the system reference the value for you. This can be anything like <code>GetComponent</code>, <code>FindObjectOfType</code> or any other method that returns the type you are caching.  

![CachedRef-1](https://user-images.githubusercontent.com/33253710/169392653-87d77564-6def-4160-a88a-9caedce3f179.png)

<br>


## Usage
To access the cached value, you can use the property <code>Value</code> or via the implicit operator. 

![CachedRef-2](https://user-images.githubusercontent.com/33253710/169392668-411f88a6-35c4-4d3a-901d-3c19866147b6.png)

![CachedRef-3](https://user-images.githubusercontent.com/33253710/169394646-81b7b83c-04ed-4060-812f-3a716573c0fe.png)

<br>

## Methods
Method | Description | Example
--- | --- | ---
<code> SetGetAction </code> | Sets the get action to the entered function. | ![CachedRef-4](https://user-images.githubusercontent.com/33253710/169395294-40d5987c-3310-444c-ad0e-aeeec4a47719.png)
<code> Clear </code> | Clears the cache value to its default value. | ![CachedRef-5](https://user-images.githubusercontent.com/33253710/169395392-1fac043f-b312-4238-8997-33aa5223f918.png)
