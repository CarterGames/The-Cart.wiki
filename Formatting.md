![Formatting](https://user-images.githubusercontent.com/33253710/177016315-6253ac3d-5a77-4ebc-a714-8faeb5cd1cf6.jpg)

<p align=center>Some helper classes for formatting numbers in different ways.</p>

# Namespace
<code>Scarlet.General</code>

<br>

# Classes
- <b>Position Format</b>, handles formatting numbers into positions like in a race or on a leaderboard.
- <b>Simple Format</b>, handles formatting numbers into generic simple style number with no prefix such as 12.7K, 1.43M etc.

# Usage
For all classes in this section, the methods are extensions of their input types so you can use them like you do with <code>ToString()</code> to update them. 

### Position Format
Returns the number eneted as a string with the appropriate suffix for the position that the number denotes them as being.

![Position Formatting](https://user-images.githubusercontent.com/33253710/167202077-d1f2be3d-4aac-4e38-b634-847769d49d5d.png)

### Simple Format
Returns the number entered as a string with the appropriate suffix for said number.

![Simple Formatting](https://user-images.githubusercontent.com/33253710/167202107-91abdc52-84c4-47b0-89a0-4eaaf1780e0b.png)