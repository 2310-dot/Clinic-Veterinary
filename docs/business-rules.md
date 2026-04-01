# Reglas de negocio y logica de agenda

Este documento define los parametros, tiempos y restricciones que rigen el algoritmo de decision del Agente de IA ("El Cerebro") y del Gestor de Flujos.  
El sistema debe programarse para cumplir estas reglas de forma estricta.

## 1. Capacidad operativa ("La cuota")

La agenda se gestiona como **inventario de minutos**, no como franjas horarias tradicionales.

| Parametro | Valor |
|---|---|
| Dias operativos | Lunes a jueves (viernes, sabado y domingo bloqueados por defecto para cirugia, salvo indicacion contraria) |
| Ventana quirurgica | 09:00 a 13:00 |
| Capacidad diaria maxima | 240 minutos por dia |
| Logica de ocupacion | Cada cita descuenta minutos segun la tabla de servicios (seccion 2) |

## 2. Tabla maestra de servicios y tiempos

El Agente de IA clasifica la peticion del cliente y asigna una duracion ("coste en tiempo").  
Ese valor se descuenta de la cuota diaria de 240 minutos.

### A) Especie: Gato (sin limite de cantidad; solo limite de tiempo)

| Servicio | Tiempo (minutos) |
|---|---|
| Esterilizacion gato macho | 12 |
| Esterilizacion gata hembra | 15 |

**Nota:** Puede aplicarse una alerta interna de "Gato callejero" cuando proceda; el tiempo asignado se mantiene estandar.

### B) Especie: Perro (sujeto a restriccion de cantidad)

El tiempo se determina por sexo y peso segun lo indique el cliente.

| Categoria | Tiempo (minutos) |
|---|---|
| Perro macho (cualquier peso) | 30 |
| Perra (0-10 kg) | 45 |
| Perra (10-20 kg) | 50 |
| Perra (20-30 kg) | 60 |
| Perra (30-40 kg) | 60 |
| Perra (>40 kg) | 70 |

## 3. Algoritmo de restriccion y bloqueo ("El Tetris")

Para confirmar una fecha, el sistema debe validar **ambas** condiciones.  
Si alguna falla, la fecha se considera **NO DISPONIBLE**.

### Regla 1: Validacion de tiempo (suma <= 240)

`(Minutos ya ocupados + Minutos de la nueva cita) <= 240`

### Regla 2: Limite de perros (maximo 2)

Si la nueva cita se clasifica como **Perro**:

`(Numero de perros del dia + 1) <= 2`

**Explicacion:** Si ya hay 2 perros programados en un dia, se bloquea ese dia para nuevas solicitudes de perro, aunque queden minutos libres.  
**Excepcion:** Esta regla no aplica a gatos. Un dia con 2 perros puede seguir aceptando gatos hasta completar los 240 minutos.

## 4. Ventanas de entrega por especie (obligatorias)

Las horas de entrega son especificas por especie y no negociables.  
El sistema solo ofrece y confirma citas cuya entrega caiga dentro de estas ventanas.

| Especie | Ventana de entrega | Dias aplicables |
|---|---|---|
| Gatos | 08:00-09:00 (estricto) | Lunes a viernes |
| Perros | 09:00-10:30 (estricto) | Dias operativos (lunes a jueves) |

### Reglas de validacion

- Gatos: No se permite entrega fuera de 08:00-09:00. En dias operativos (lun-jue), los gatos usan esta ventana; el viernes (si se habilita para gatos), se mantiene la misma ventana.
- Perros: No se permite entrega fuera de 09:00-10:30.

### Resumen

- Gatos: entrega 08:00-09:00, lunes-viernes.
- Perros: entrega 09:00-10:30, lunes-jueves (dias operativos).

## 5. Protocolo de comunicacion y logistica

El sistema debe gestionar expectativas distinguiendo entre **reserva** y **entrega**.

| Regla | Descripcion |
|---|---|
| Ocultar horarios quirurgicos | El cliente nunca elige una hora concreta (ej. 10:30); solo elige el **dia** |
| Mensaje de entrega por especie | Al confirmar, el sistema comunica automaticamente la ventana correcta: Gatos: "El gato debe ser entregado estrictamente entre las 08:00 y las 09:00 de la manana." Perros: "El perro debe ser entregado estrictamente entre las 09:00 y las 10:30 de la manana para su preparacion." |
| Protocolo de ayuno | Las instrucciones de ayuno (desde medianoche de la noche anterior) se adjuntan al mensaje final de confirmacion |
