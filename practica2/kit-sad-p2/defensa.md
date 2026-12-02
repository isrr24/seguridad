# Defensa · Variante 4
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: A2 y A7
- Qué miré para encontrarla (orden y lo que vi): Mire nftables.conf
- Qué estaba mal y por qué rompía esas pruebas: estaba mal porque me habia cambiado la linea donde decia que si entran de la calle a la lan fuera y los puso al revés, si entraban de la lan y iban a la calle fuera.
- Cómo lo arreglé: volví a poner iifname $LAN oifname $WAN drop.
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala): iifname $VPN oifname $DMZ ip saddr $ENOLOGA ip daddr $TIENDA tcp dport 433 accept comment "Defensa"
- En qué tabla y cadena, y por qué ahí: en nftables.conf en la cadena forward porque es donde ponemos cuando se refieren a 2 redes diferentes.
- Lo que sale en la comprobación: No se porque pero nada y si he aplicado.
- Pruebas del comprobador que cambian, y por qué: 

