![Instance](https://user-images.githubusercontent.com/33253710/177016517-d71b0b65-92ba-4fa1-9c89-ad0756b12dc2.jpg)

<p align=center>A modular class to handle an instance of another class. Ideal for static instances of a class that also needs to be instanced more than once. </p>

# Namespace
<code>Scarlet.ModularComponents</code>

<br>

# Summary
This is a class, so you use it as you'd expect with a normal custom class. The class need to be initialised via the constructor for it to function. The make the instance static you'll just need to define your field as static and it will work like a static instance as you'd normally write it. 

<br>

## Definition
![Instance_01](https://user-images.githubusercontent.com/33253710/169563775-a74d90a5-0185-41c4-a7fd-e126e105e15f.png)

<br>

## Initialise
The constructor takes a either a reference of the type or a <code>Func</code> to let the system reference the value for you. This can be anything like <code>GetComponent</code>, <code>FindObjectOfType</code> or any other method that returns the type you are caching.  

![instance_02](https://user-images.githubusercontent.com/33253710/169563828-0cac4e17-13f6-49b7-ad03-dc4b0505a5dc.png)<br>
![instance_02_02](https://user-images.githubusercontent.com/33253710/169564194-c1819633-c0c3-4b17-b087-ec82c298308e.png)

<br>

## Usage
To access the instance value, you can use the property <code>Value</code> or via the implicit operator.

![instance_03](https://user-images.githubusercontent.com/33253710/169564294-0b1e2c37-4290-48c7-902d-5c9ab0b8d7c5.png)<br>
![instance_04](https://user-images.githubusercontent.com/33253710/169564301-42410b71-245c-4a37-b009-a978832e46b1.png)