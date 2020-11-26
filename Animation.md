<h3>Animation<h3>
<h4>How I can create a animation?</h4>
<p>
With the <a href="https://dev.bukkit.org/projects/holographic-displays">Holographic Displays</a> plugin you can create in the plugins\HolographicDisplays\animations directory the new animation file.
</p>

<b>Example</b>
```
Speed: 0.3
&7
&7Hello
&7Hello, welcome
&7Hello, welcome on
&7Hello, welcome on my
&7Hello, welcome on my server
```
<p>
Save the file as "hello.txt".<br>
Please note that the name does not contain any spaces.
</p>

<h4>How I can whitelist a animation?<h4>
<p>Go the config file and add to the "animation" section the name of the animation file.</p>
<b>Example</b>

```
animation:
  enabled: true
  price: 15000
  whitelist:
  - '{a: hello.txt}'
```