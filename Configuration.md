<h3>Configuration</h3>

    config:
      version: 0.0.7
      setup: true
    playerhologram:
      global: true
      shop:
        enabled: true
        price: 5000
      interaction:
        enabled: true
      item:
        enabled: true
        allow:
          drop: false
          itemframe: false
          death: false
          inventory: false
      upgrade:
        enabled: true
        color:
          enabled: false
          price: 5000
        line:
          enabled: true
          price: 1000
        placeholder:
          enabled: true
          price: 5000
          whitelist:
          - '{time}'
          - '{player}'
          - '{displayname}'
        animation:
          enabled: true
          price: 15000
          whitelist:
          - '{a: example.txt}'
          - '{a: example2.txt}'
      group:
        vip:
          amount: 10
          line:
            min: 2
            max: 10
        vip2:
          amount: 15
          line:
            min: 3
            max: 15
      performance:
        load:
          join: false
          startup: true
      world:
        blacklist:
        - test_world
        - my_world_nether
      input:
        blacklist:
        - bad1
        - bad2