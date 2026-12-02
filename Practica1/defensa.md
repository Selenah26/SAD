# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: bloque A5 y bloque A6
- Qué miré para encontrarla (orden y lo que vi):nftables.conf
- Qué estaba mal y por qué rompía esas pruebas:
- Cómo lo arreglé:
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):iifname $VPN oifname $DMZ ip saddr $ENOLOGA ip daddr $TIENDA tcp dport 80 accept
- En qué tabla y cadena, y por qué ahí:
- Lo que sale en la comprobación: root@enologa:/# curl -s --max-time 3 http://172.16.20.10:80
Tienda online de Bodegas Atlantico · producto 
root@enologa:/# 

- Pruebas del comprobador que cambian, y por qué: