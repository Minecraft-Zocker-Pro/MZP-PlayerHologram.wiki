<h3>Placeholder</h3>
<h4>How I can whitelist a placeholder?<h4>
<p>Go to the config file and add the wanted placeholder</p>

```
placeholder:
 enabled: true
 price: 5000
 whitelist:
 - '%player_name%'
 - '{time}'
 - '{player}'
 - '{displayname}'
```

<p>Only %placeholder% and {placeholder} variants are supported</p>