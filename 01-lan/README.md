# 01 · LAN, segmentación y salida exterior

[Ejercicio6.pkt](Ejercicio6.pkt) reúne la configuración final. Los seis archivos permiten recorrer la evolución desde una LAN básica hasta una red segmentada.

![Topología de la LAN](topologia.png)

| Archivo | Qué observar |
| --- | --- |
| [Ejercicio1](Ejercicio1.pkt) | Conectividad básica entre equipos de una LAN. |
| [Ejercicio2](Ejercicio2.pkt) | Asignación de direcciones a los clientes mediante DHCP. |
| [Ejercicio3](Ejercicio3.pkt) | Elección del puente raíz y detección de enlaces redundantes con STP. |
| [Ejercicio4](Ejercicio4.pkt) | Salida hacia un servidor web de una red simulada mediante NAT/PAT. |
| [Ejercicio5](Ejercicio5.pkt) | Extensión de la LAN mediante un punto de acceso Wi-Fi. |
| [Ejercicio6](Ejercicio6.pkt) | Separación de equipos Wi-Fi y cableados mediante VLAN, troncales y subinterfaces de router. |

## Comprobaciones

- En **Desktop → IP Configuration** de un cliente, comprueba que DHCP asigna dirección, puerta de enlace y DNS. En el ejercicio 6 compara un cliente cableado con uno inalámbrico.
- En la CLI del switch, usa `show vlan brief`, `show interfaces trunk` y `show spanning-tree` para comprobar la asignación de puertos, los enlaces troncales y el puente raíz.
- Genera tráfico hacia el servidor web externo simulado y consulta `show ip nat translations` en el router de borde. La traducción aparece tras generar tráfico.
