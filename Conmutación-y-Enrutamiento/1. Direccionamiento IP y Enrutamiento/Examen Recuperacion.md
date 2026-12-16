# Examen de recuperación: direccionamiento y enrutamiento estático

## Instrucciones

Diseñe e implemente en Packet Tracer la topología presentada en el pizarrón. Utilice el diagrama siguiente como referencia de la organización por regiones, zonas y ciudades.

Su solución debe cumplir con los siguientes requisitos:

1. Elaborar un esquema de direccionamiento para las LAN y los enlaces entre routers.
2. Configurar enrutamiento estático y aplicar sumarización de rutas.
3. No utilizar rutas por defecto.
4. Incluir al menos una PC en cada LAN para realizar pruebas de conectividad.

El diagrama representa la jerarquía de regiones, zonas y ciudades; no muestra los enlaces WAN entre ciudades. Para implementar las conexiones, siga la topología presentada en el pizarrón.

## Diagrama de referencia

```mermaid
flowchart TB
    %% Red ficticia para Conmutación y Enrutamiento
    %% Estructura jerárquica: regiones, zonas y ciudades

    subgraph R1["REGIÓN 1 · Mundos del Núcleo"]
        direction TB
        subgraph R1Z1["Zona 1 · Sector Corellia"]
            R1Z1C1["Coronet City<br/>Corellia"]
            R1Z1C2["Hanna City<br/>Chandrila"]
        end
        subgraph R1Z2["Zona 2 · Sector Naboo"]
            R1Z2C1["Aldera<br/>Alderaan"]
            R1Z2C2["Theed<br/>Naboo"]
        end
    end

    subgraph R2["REGIÓN 2 · Borde Exterior"]
        R2C1["Mos Espa<br/>Tatooine"]
        R2C2["Mos Eisley<br/>Tatooine"]
    end

    subgraph R3["REGIÓN 3 · Mundos Remotos"]
        subgraph R3Z1["Zona 1 · Sector Bespin"]
            R3Z1C1["Cloud City<br/>Bespin"]
        end
        subgraph R3Z2["Zona 2 · Sector Kamino"]
            R3Z2C1["Tipoca City<br/>Kamino"]
            R3Z2C2["Keldabe<br/>Mandalore"]
        end
    end

    subgraph R4["REGIÓN 4 · Sector Mandalore"]
        R4C1["Sundari<br/>Mandalore"]
    end

    %% Solo se muestran relaciones de jerarquía.
    %% No se incluyen enlaces WAN entre ciudades.
    R1 --> R1Z1
    R1 --> R1Z2
    R1Z1 --> R1Z1C1
    R1Z1 --> R1Z1C2
    R1Z2 --> R1Z2C1
    R1Z2 --> R1Z2C2
    R2 --> R2C1
    R2 --> R2C2
    R3 --> R3Z1
    R3 --> R3Z2
    R3Z1 --> R3Z1C1
    R3Z2 --> R3Z2C1
    R3Z2 --> R3Z2C2
    R4 --> R4C1

    classDef city fill:#eaf2f8,stroke:#34495e,color:#17202a;
    class R1Z1C1,R1Z1C2,R1Z2C1,R1Z2C2,R2C1,R2C2,R3Z1C1,R3Z2C1,R3Z2C2,R4C1 city;
```

## Evidencias a entregar

1. **Esquema de direccionamiento:** identifique las redes y las direcciones asignadas a las interfaces y equipos.
2. **Tablas de enrutamiento:** incluya la tabla de cada router y muestre las rutas estáticas y sumarizadas configuradas.
3. **Pruebas de conectividad:** presente el resultado de tres pruebas `ping`, cada una desde una LAN hacia otra LAN de una región diferente. Utilice tres LAN de origen y tres LAN de destino.
4. **Archivo de Packet Tracer:** entregue el archivo de la topología con las configuraciones realizadas.
5. **Trabajo realizado en papel:** suba fotografías o un archivo escaneado, legibles y completos, de los diagramas, cálculos, operaciones en binario y demás procedimientos que haya realizado en papel.
