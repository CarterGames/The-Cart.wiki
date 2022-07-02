![ObjectPool](https://user-images.githubusercontent.com/33253710/177016523-12da409f-0317-4d0f-bdce-5c245d426896.jpg)

<p align=center>A modular class to handle basic generic object pooling.</p>

# Namespace
<code>Scarlet.ModularComponents</code>

<br>

# Summary
This is a class, so you use it as you'd expect with a normal custom class. The class need to be initialised via the constructor for it to function. 

<br>


## Definition
![objpool_01](https://user-images.githubusercontent.com/33253710/169569627-7eb847ca-c5e8-4b4d-b6ef-340ece90a760.png)

<br>



## Initialise
The constructor requires a prefab or template object along with a parent to set the members object to be children of by default. You also need to define the size of the pool by default, but it will auto expand for you unless you tell the system otherwise.

![objpool_02](https://user-images.githubusercontent.com/33253710/169569656-b0195419-7f9c-4902-b3da-31301538c55d.png)

<br>



## Usage
To get the next free object from the pool, you just call the <code>Assign()</code> method. This will return the next free element, if you have set the system to auto expand, it will create a new member if there are none free, otherwise it will let you know via a log error that there are no free members left if it has run out. 

![objpool_03](https://user-images.githubusercontent.com/33253710/169570219-6c417feb-30bd-4594-b502-dc04c01339e8.png)

To return members when you are finished with them, you simply call the <code>Return()</code> method on the pool. Ideally you perform any disabling/resetting actions before you call this method.

![objpool_05](https://user-images.githubusercontent.com/33253710/169570429-1885ebb6-2675-445c-a64b-ad4cf7e22f88.png)

To toggle the expanding setup, you can set the <code>ShouldExpand</code> property to true or false respectively. By default this value is true.  

![objpool_04](https://user-images.githubusercontent.com/33253710/169570619-ea98433a-ef25-4558-b641-04a49dff2d87.png)

<br>

## Properties
Property| Description | Example
--- | --- | ---
<code> IsInitialised </code> | Checks to see if the pool is initialised. | ![objpool_07](https://user-images.githubusercontent.com/33253710/169571209-2c0cdaa1-67a8-4f6d-b918-b98c7067b202.png)
<code> ShouldExpand </code> | Defines whether or not the pool should expand when it is out of member objects. | ![objpool_04](https://user-images.githubusercontent.com/33253710/169571249-dbf9340a-5cff-489f-b9a5-3baabc7d9b89.png)

<br>

## Methods
Method | Description | Example
--- | --- | ---
<code> Assign() </code> | Gets the first free member or creates a new member to return. | ![objpool_03](https://user-images.githubusercontent.com/33253710/169570823-db975547-a090-42d1-b04f-8b760dd03ce7.png)
<code> Return(T member) </code> | Returns the member to the pool. | ![objpool_05](https://user-images.githubusercontent.com/33253710/169570898-e74a356a-bf6f-4b92-b157-1777a15fb48f.png)
<code> Clear() </code> | Resets the pool to a default state. | ![objpool_06](https://user-images.githubusercontent.com/33253710/169570945-f5011668-90e7-48a3-94f4-bf584a7fb8e6.png)