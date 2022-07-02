![Extensions](https://user-images.githubusercontent.com/33253710/177016206-bdee4c1b-7b29-4106-a057-556ce4e9238d.jpg)

<p align=center>A collection of extensions scripts to help with some common value edits that take a lot of space/time to write.</p>

# Namespace
<code>Scarlet.Extensions</code>

<br>

# Table of Contents
- [Array Extensions](#Array-Extensions)
- [Vector Extensions](#Vector-Extensions)

<br>

# Summary
All of the scripts are extension classes so all methods in them are designed to be used like <code>ToString()</code> does. 


<br>

# Classes

### Array Extensions
Provides some useful methods for dealing with arrays.

Method | Description | Example
--- | --- | ---
<code>IsEmptyOrNull</code> | Checks to see if the array is empty or null. | ![ArrayExtensions_01](https://user-images.githubusercontent.com/33253710/169566458-bf498d25-1958-4047-9021-6f3625e284a0.png)


<br>


### Vector Extensions
Provides some useful methods for some vector math that I sometimes forget the ordering of or how to write off the top of my head.

Method | Description | Example
--- | --- | ---
<code>DirectionTo</code> | Gets the direction to the inserted vector from the vector it is called from. | ![VectorExtDirectionTo](https://user-images.githubusercontent.com/33253710/167201664-f3e9e9c1-3d1e-4b1e-8230-97495c17988a.png)
<code>Line</code> | Gets the line between both vectors. | ![VectorExtLine](https://user-images.githubusercontent.com/33253710/167201819-f3ee6a7d-8856-461d-9f77-6e323090ca02.png)
<code>MidPoint</code> | Gets the middle point between the two vectors. | ![VectorExtMidPoint](https://user-images.githubusercontent.com/33253710/167201943-058f9902-39a6-4586-ab03-5e271cef0b59.png)
<code>With</code> | Lets you edit the vector x,y,z individually without needed to define a new vector. | ![VectorExtWith](https://user-images.githubusercontent.com/33253710/167201848-f67ff4fa-cf83-432f-9800-e8cf04bd0222.png)