![Referencing](https://user-images.githubusercontent.com/33253710/177016510-9cadb783-b909-4733-b5df-88800b373b26.jpg)

<p align=center>Classes to help with referencing between scripts.</p>

# Namespace
<code>Scarlet.General</code>

<br>

# Usage
The class is static so all you need to do is to use the classes method <code>GetComponentFromScene()</code> or <code>GetComponentsFromScene()</code>. Note this just gets from the active scene. If using a multi-scene setup then its recommended you get <code>MultiSceneRef</code> from <a href="https://github.com/JonathanMCarter/MultiScene">Multiscene</a>. The script works by getting all root objects in the scene and checking their children for the scrip tin question instead of going through each object individually.

For a single reference of just 1 object/script use the following. This uses the multiple get method but returns the first found. 

![SceneRef-single](https://user-images.githubusercontent.com/33253710/167202662-66864e08-a0f7-4655-b7f6-4ac21a68d1c9.png)

For multiple, you can get a list of all found using the following. 

![SceneRef-collection](https://user-images.githubusercontent.com/33253710/167202681-9b6c547b-e013-4d54-be2e-454c7c40c310.png)