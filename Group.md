<h3>Group</h3>
<p>
With the group system in the config file you can give your players different settings.
</p>

<b>Where I can find the group section?</b>

<p>
Go to the plugins folder plugins/MZP-PlayerHologram and open the playerhologram.yml file. Scoll down and you will find the group section.<br>
Example output
</p>

```
  group:
    vip:
      amount: 10
      line:
        min: 2
        max: 10
```

<p>
The name "vip" can be changed how you want it. <br>
"Amount" means, how many holograms can the player have. <br>
"Line Min" means, how many minimum lines can have his hologram. <br>
"Line Max" means, how many maximum lines can have his hologram. <br>
</p>

<b>How can I assign the group?<b>
<p>
You can asign the group with your permission system. In this example the permission would be "mzp.playerhologram.group.vip".
</p>

<b>Why everyone have 3 holograms as default?</b>
<p>
If you didn't setup the group system correctly for your players, then the plugin will use 3 holograms as default.
</p>
