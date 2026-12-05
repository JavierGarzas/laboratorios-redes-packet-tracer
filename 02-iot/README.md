# 02 · Domótica y acceso remoto

La simulación evoluciona desde una casa con dispositivos Wi-Fi hasta el control remoto desde una red móvil simulada. El servidor de registro reúne dispositivos como puertas, iluminación y sensores.

![Topología de domótica](topologia.png)

| Archivo | Escenario |
| --- | --- |
| [Ejercicio 1](ejercicio1.pkt) | Casa inteligente y servidor de registro local. |
| [Ejercicio 2](Ejercicio2.pkt) | Conexión DSL a un ISP simulado con servicios de DHCP, DNS y registro IoT. |
| [Ejercicio 3](Ejercicio3.pkt) | Acceso al registro IoT desde un smartphone en la red celular simulada. |

## Comprobaciones

- En el primer escenario, comprueba que los dispositivos reciben un direccionamiento de la red doméstica. En los escenarios DSL, comprueba por separado la red interna y el enlace del router doméstico al ISP.
- Abre el navegador de un cliente y visita el servidor de registro del escenario. En el escenario con ISP puedes usar el nombre configurado en `ISP_DNS`. Para la cuenta de registro publicada, los valores de simulación son `laboratorio` y `DemoIoT2025`.
- En el tercer escenario, comprueba la IP del smartphone conectado a la red celular, abre el registro y cambia el estado de un actuador. Observa si el cambio se refleja en la topología.
