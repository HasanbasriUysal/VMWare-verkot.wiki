# VBWare kehitysympäristönä
Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro -versiossa on myös mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vasta ohjelmakoodin versiohallintaa.

## VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (fuest) se liitetään johonkin kolmesta VMWare vakioverkosta. Oletuksena uusi kone luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa se on vakioitu siten, että NAT-