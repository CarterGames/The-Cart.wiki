![MinMax](https://user-images.githubusercontent.com/33253710/177016549-3191c1fb-a02f-4123-b720-dfcbcd89b509.jpg)

<p align=center>A system for getting a value between a set min and max value.</p>

# Namespace
<code>Scarlet.General</code>

<br>

The Min/Max system is handy for getting values between a min & max range. Most useful for getting a random value between a range that you can define in 1 field instead of multiple. 

# Usage
There are varients for <code>int</code>, <code>float</code> or <code>double</code>. You can define the min and/or max with the constructor for the class or via the inspector, the system has a custom property drawer for ease of use.

![Min max INspector Look](https://user-images.githubusercontent.com/33253710/167203971-f7fefc50-b694-4271-9a1e-2e49ee6f8fad.png)

By default the constructor sets a min/max between 0/1 unless you specify the range yourself. If using a serialised version you don't need to initialize it yourself. 

![Min Max Example 2](https://user-images.githubusercontent.com/33253710/167203982-f70d8da0-3fbc-4771-be28-c860b8d7230e.png)

To get a value within the range you can just call the <code>Random()</code> like so.

![Min Max Example 1](https://user-images.githubusercontent.com/33253710/167203996-5dbd05f1-a82b-4601-a1a0-e8f3d5359d2a.png)