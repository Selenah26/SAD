# Respuestas · Práctica 2 · Bodegas Atlántico

> Rellena este fichero en tu ordenador. Va en la entrega (`./lab.sh entregar`) y en la defensa te pueden preguntar por él.

## Bloque A · Piensa como un atacante (nmap)

Desde la calle: `./lab.sh cliente` y dentro `nmap -Pn -p 22,80,443,5432,8080 198.51.100.254`. Pega la salida:

```
root@cliente:/# nmap -Pn -p 22,80,443,5432,8080 198.51.100.254
Starting Nmap 7.95 ( https://nmap.org ) at 2026-11-13 22:11 UTC
Nmap scan report for sad-p2-fw.sad-p2_calle (198.51.100.254)
Host is up (0.000033s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
5432/tcp filtered postgresql
8080/tcp filtered http-proxy
MAC Address: AE:EC:97:F0:F8:44 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.30 seconds
root@cliente:/# 

```

## Bloque A · El contador

Después de `./lab.sh comprobar`, mira `./lab.sh ver`. ¿Cuántos paquetes lleva el contador de A6? ¿Quién los ha mandado?

>

## Bloque B · La prueba del cifrado

En el firewall (`./lab.sh fw`): `tcpdump -ni wan host 198.51.100.62 -c 6`. Mientras, en otra terminal, el comercial
(`./lab.sh comercial`) hace `curl http://172.16.10.20:8080`. Pega lo que sale en el firewall:

```selena@selena-G5-GD:~/SAD/Practica1$ ./lab.sh fw 
root@fw:/# tcpdump -ni wan host 198.51.100.62 -c 6
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wan, link-type EN10MB (Ethernet), snapshot length 262144 bytes
22:55:15.417630 IP 198.51.100.62.44494 > 198.51.100.254.51820: UDP, length 96
22:55:15.417781 IP 198.51.100.254.51820 > 198.51.100.62.44494: UDP, length 96
22:55:15.417830 IP 198.51.100.62.44494 > 198.51.100.254.51820: UDP, length 96
22:55:15.417846 IP 198.51.100.62.44494 > 198.51.100.254.51820: UDP, length 176
22:55:15.417871 IP 198.51.100.254.51820 > 198.51.100.62.44494: UDP, length 96
22:55:15.417964 IP 198.51.100.254.51820 > 198.51.100.62.44494: UDP, length 304
6 packets captured
10 packets received by filter
0 packets dropped by kernel
root@fw:/# exit
exit

```

En dos líneas: ¿qué se ve por la calle y qué NO se ve?

>

## Bloque C · Para la defensa (C4)

Del **mismo ataque** (la inyección a la web): ¿qué ve el vigilante de la red (el IDS) y qué ve el portero de la web? ¿Por qué hacen falta los dos?

>Suricata ve los paquetes que llegan a la IP pública y, si el tráfico va sin cifrar, puede detectar el patrón de la inyección en la URL y lanzar una alerta. Pero es un IDS: avisa y no bloquea, así que el ataque sigue su camino y la web responde 200.

>WAF lee la petición HTTP completa (URL, parámetros, cabeceras) ya decodificada y en modo On, la bloquea con un 403 antes de que llegue a la tienda.

>Hacen falta los dos por que se complementan: Suricata ve toda la red (pings, escaneos, fuerza bruta al SSH) y el WAF entiende y bloquea los ataques web pero solo ve HTTP. Juntos dan visibilidad en toda la red y protección precisa en la web.

## Bloque D · La nota del servidor (D0 y D4)

Nota del análisis **antes** de bastionar (D0):

>

Nota **después** (D4). ¿Por qué no llega a 100? ¿Significa que el servidor sigue inseguro? Comenta un aviso que siga saliendo.

>Nota del servidor (hardening index): 62 / 100
No llega a 100 porque Lynis revisa todo el sistema y yo solo he endurecido SSH, Fail2ban y Nginx; el resto son mejoras opcionales.
No la nota es orientativa y lo importante ya está cubierto, lo que queda son mejoras extra.
HTTP-6710, que pide HTTPS en Nginx; ahora se sirve por HTTP sin cifrar y arreglarlo exige un certificado TLS y el puerto 443, algo que va más allá de este bloque.
