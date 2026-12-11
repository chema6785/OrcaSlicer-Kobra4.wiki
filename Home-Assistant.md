# Home Assistant

Kobra 4 Server puede hablar con tu **Home Assistant** por **Nabu Casa** (aunque esté en otra casa), sin abrir puertos. Sirve para dos cosas:

- publicar **sensores de la impresora** para tus automatizaciones;
- usar **Spoolman** (complemento de Home Assistant) como inventario de bobinas (ver [[Bobinas y Spoolman|Bobinas-y-Spoolman]]).

## Conectarlo

1. En Home Assistant: tu perfil → **Seguridad** → **Tokens de acceso de larga duración** → *Crear token*. Tiene que ser de un **usuario administrador** (hace falta para entrar en Spoolman). Cópialo.
2. En el programa, **Home Assistant, Spoolman y Thingiverse…**: pega tu dirección de Nabu Casa (`https://….ui.nabu.casa`) y el token, y pulsa **Probar conexión**. Debe decir "token correcto" y cuántas bobinas tiene Spoolman.
3. Reinicia el servidor.

El token se queda solo en `config.json` de tu PC. Spoolman no tiene contraseña ni puerto propio: el PC pide a Home Assistant una sesión de *ingress* y le habla a través de ella.

> Si el SSL de Python falla con Nabu Casa (pasa a rachas en algunos PC), el programa cambia solo al **SSL de Windows** durante 6 horas; en el registro sale "🔒 … uso el de Windows".

## Sensores

Cada minuto (solo si algo cambió, y cada 5 min para que vuelvan tras reiniciar HA) se publican:

| Sensor | Qué es |
|---|---|
| `sensor.kobra4_estado` | libre, imprimiendo, en pausa, desconectada… (atributos `archivo` y `en_pausa`) |
| `sensor.kobra4_progreso` | % de la impresión |
| `sensor.kobra4_tiempo_restante` | minutos |
| `sensor.kobra4_boquilla`, `sensor.kobra4_cama` | temperaturas (°C) |
| `sensor.kobra4_archivo` | lo que se imprime |
| `sensor.kobra4_ultimo_aviso` | el último aviso enviado |
| `sensor.kobra4_ace` | ranuras cargadas; el atributo `ranuras` lleva material, color y gramos de cada una |

Se apagan en la misma ventana del programa.

## Ejemplos de automatizaciones

En *Ajustes → Automatizaciones → YAML*:

```yaml
- alias: Kobra 4 terminada
  triggers:
    - trigger: state
      entity_id: sensor.kobra4_estado
      from: imprimiendo
      to: libre
  actions:
    - action: notify.notify
      data:
        message: "La Kobra 4 ha terminado {{ state_attr('sensor.kobra4_estado', 'archivo') }}"

- alias: Kobra 4 posible fallo
  triggers:
    - trigger: state
      entity_id: sensor.kobra4_ultimo_aviso
  conditions:
    - condition: template
      value_template: "{{ '🍝' in trigger.to_state.state }}"
  actions:
    - action: light.turn_on
      target:
        entity_id: light.taller
      data:
        color_name: red

- alias: Kobra 4 quedan 10 minutos
  triggers:
    - trigger: numeric_state
      entity_id: sensor.kobra4_tiempo_restante
      below: 10
  conditions:
    - condition: state
      entity_id: sensor.kobra4_estado
      state: imprimiendo
  actions:
    - action: notify.notify
      data:
        message: "A la Kobra 4 le quedan menos de 10 minutos"
```

> El token de Home Assistant da acceso a **toda tu casa**: no lo compartas, y si dejas de usarlo, bórralo en tu perfil de HA.
