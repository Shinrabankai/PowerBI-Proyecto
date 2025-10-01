# Medidas DAX – Dashboard de Ciberseguridad

Este documento contiene las principales medidas utilizadas en el dashboard de Power BI.

---


🔹 Total En Proceso

Total En Proceso = 
VAR Total = CALCULATE(
    COUNTROWS(Alertas),
    Alertas[Estado] = "En Proceso"
)
RETURN
COALESCE(Total, 0)



🔹 Total Pendiente

Total Pendiente = 
VAR Total = CALCULATE(
    COUNTROWS(Alertas),
    Alertas[Estado] = "Pendiente"
)
RETURN
COALESCE(Total, 0)


🔹 Total Resuelto

Total Resuelto = 
VAR Total = CALCULATE(
    COUNTROWS(Alertas),
    Alertas[Estado] = "Resuelto"
)
RETURN
COALESCE(Total, 0)


🔹 Total Alertas

Total Alertas = COUNTROWS(Alertas)


🔹 Total Estratégico


Total Estrategico = 
VAR Total = CALCULATE(
    COUNTROWS(Alertas),
    Alertas[Nivel] = "Estratégico"
)
RETURN
COALESCE(Total, 0)




🔹 Total Operativo


Total Operativo = 
CALCULATE(
    COUNTROWS(Alertas),
    Alertas[Nivel] = "Operativo"
)



🔹 Total Táctico


Total Tactico = 
CALCULATE(
    COUNTROWS(Alertas),
    Alertas[Nivel] = "Táctico"
)



🔹 Porcentaje Estratégico


PorcentajeEstrategico = 
DIVIDE(
    CALCULATE(COUNTROWS(Alertas), Alertas[Nivel] = "Estrategico"),
    COUNTROWS(Alertas),
    0
)



🔹 Porcentaje Operativo

PorcentajeOperativo = 
DIVIDE(
    CALCULATE(COUNTROWS(Alertas), Alertas[Nivel] = "Operativo"),
    COUNTROWS(Alertas),
    0
)



🔹 Porcentaje Táctico


PorcentajeTactico = 
DIVIDE(
    CALCULATE(COUNTROWS(Alertas), Alertas[Nivel] = "Táctico"),
    COUNTROWS(Alertas),
    0
)



🔹 Tiempo Promedio de Resolución (horas)


TiempoPromedioResolucionHoras = 
AVERAGEX(
    Alertas,
    DATEDIFF(Alertas[Fecha Incidente], Alertas[FechaActualizacion], HOUR)
)


