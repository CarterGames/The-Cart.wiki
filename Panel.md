![Panels](https://user-images.githubusercontent.com/33253710/177047159-7d8a8874-5da7-4831-809c-fb1b4b59d126.jpg)

<p align=center>The panels system is a basic UI setup for UI panels with tweening to open & close the panels.</p>

# Namespace
<code>Scarlet.PanelSystem</code>

<br>

# Dependencies
<code>Events System</code>
<code>Easing</code>

<br>

# Setup
Follow the steps below to create a panel setup.
1. Create a new canvas and set it up as you wish.
2. Add either the <code>Panel</code> or <code>PanelE</code> script to the canvas object. This will add a canvas group as well if there isn't one already.
3. Setup the <code>panelId</code> for the panel to make it unique.
4. Edit the fade speed for how fast the canvas group fades in & out.
5. Set the easing for the panel reveal & hiding. Set this to <code>None</code> is you just want it to appear & disappear.
6. Set the panel object to the parent of all the UI you want to reveal using the system.

<br>

# Variants
## Panel (Base)
The panel scripts all inherits from this script, it holds the main logic for the system to function.

## PanelE (Variant)
The same as the panel, but with exposed UnityEvents for <code>OnPanelOpenStarted</code>, <code>OnPanelOpenComplete</code>, <code>OnPanelCloseStarted</code> & <code>OnPanelCloseComplete</code> so you can assign logic to run in the inspector when they are called. Just like the internally scripted events in the system already.

<br>

# Usage
To open a panel, used the <code>OpenPanel()</code> method on the panel. To close it use the <code>ClosePanel()</code> method. Simple as that. 

![Panel Open-Close](https://user-images.githubusercontent.com/33253710/177048778-edd7bbc4-7210-4758-a448-f4a27aefcc85.png)


# Scripting
Coming Soon!
<!--
## Properties

Method | Description | Example
--- | --- | ---
<code>IsPanelOpen</code> | Checks to see if the panel is currently open. | ![Panel - Is Open Example](https://user-images.githubusercontent.com/33253710/177049215-3a7cd1f8-e42e-43d0-b22c-9bd0291234dd.png)
<code>PanelId</code> | Returns the Id of the panel | ![Panel id](https://user-images.githubusercontent.com/33253710/177051194-c9f7c068-eb07-43c4-a4f4-b7b6a9c7ab63.png)


## Methods

Method | Description | Example
--- | --- | ---
<code>OpenPanel()</code> | Opens the panel this was called on. | ![Panel - Is Open Example](https://user-images.githubusercontent.com/33253710/177049215-3a7cd1f8-e42e-43d0-b22c-9bd0291234dd.png)
<code>ClosePanel()</code> | Closes the panel this was called on. | ![Panel - Is Open Example](https://user-images.githubusercontent.com/33253710/177049215-3a7cd1f8-e42e-43d0-b22c-9bd0291234dd.png)
-->