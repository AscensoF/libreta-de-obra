# Libreta Obra

Aplicación para el móvil con la que un profesional de reformas prepara y envía el presupuesto antes de salir de casa del cliente. Dicta lo que hay que hacer y la IA propone las partidas con sus precios.

*Mobile app that lets tradespeople dictate a job on site and send the quote before leaving.*

**[Abrir la versión de prueba](https://libreta-obra.vercel.app/)** (solo con datos inventados)

![Libreta Obra en el móvil](./obra-00-hero-showcase.png)

## El problema

Quien trabaja en reformas anota en papel, guarda fotos sueltas y manda audios. El presupuesto se escribe por la noche, llega tarde y a veces se pierde el trabajo.

## Qué hace

- **Visitas:** muestra cuánto hay enviado, aceptado y por cobrar.
- **Dictado por estancia:** se habla, y la aplicación convierte la nota en partidas.
- **Medidas:** calcula los metros de suelo y paredes, y descuenta los huecos.
- **Precios desde una foto:** la IA lee un presupuesto antiguo y carga las tarifas.
- **Presupuesto:** desglose por estancia, ayuda para elegir IVA del 10 % o del 21 %, PDF y envío por WhatsApp.

| Visitas | Dictado y medidas | Mis precios | Presupuesto |
| :---: | :---: | :---: | :---: |
| ![Visitas](./obra-01-visitas-pipeline.png) | ![Dictado](./obra-02-dictado-voz-medidas.png) | ![Precios](./obra-03-catalogo-precios-ia.png) | ![Presupuesto](./obra-04-presupuesto-iva-whatsapp.png) |

Los clientes y las obras de las capturas son de ejemplo.

## Decisiones de diseño

- Se usa con una mano: botones grandes y mucho contraste.
- Funciona sin cobertura y sincroniza después.
- Trae datos de ejemplo para entender el recorrido completo desde el primer minuto.
- La IA entiende el dictado y elige la partida; las cantidades y los importes los calcula la aplicación. En las pruebas, los modelos se equivocaban al multiplicar medidas.

El código es privado porque la aplicación está en uso.

## Autoría

**Miguel Scarabaggio**, Solutions Specialist. Defino el producto con el cliente, diseño la interfaz y desarrollo el código con Claude (Anthropic).

[LinkedIn](https://www.linkedin.com/in/miguel-scarabaggio/) · [FARO](https://faro.ascensofinanciero.com) · miguel.scarabaggio@gmail.com

© 2026 Miguel Scarabaggio. Todos los derechos reservados.
