# 03 · Monitorización con SNMP

Laboratorio de gestión de routers por SNMP. Las topologías de la [actividad 1](Actividad1.pkt) y la [actividad 2](Actividad2.pkt) incluyen routers, segmentos de clientes y una estación de consulta.

![Topología de monitorización](topologia.png)

## Comprobaciones

1. Abre **Desktop → MIB Browser** en un PC de la topología. Configura la dirección de un router alcanzable y la comunidad de lectura **`lab-read`**.
2. Consulta con una operación **GET** el OID `.1.3.6.1.2.1.1.5.0` (`sysName.0`). El resultado esperado identifica el router consultado.
3. Recorre `.1.3.6.1.2.1.2.2` para revisar la tabla de interfaces. Compara los índices y las descripciones con la CLI del router.
4. Si el agente expone la tabla IPv4, consulta `.1.3.6.1.2.1.4.21` y contrasta sus entradas con el encaminamiento configurado.

Las comunidades son exclusivas de la simulación académica. Estas pruebas trabajan con consultas de lectura.
