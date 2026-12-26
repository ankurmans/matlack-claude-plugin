# Matlack para Claude

[English](README.md)

Matlack sirve para preparar y enviar propuestas, presupuestos y acuerdos para firma electrónica. Este plugin conecta Claude a tu cuenta de Matlack e incluye nueve skills.

## Qué puedes hacer

- Preparar borradores de propuestas, presupuestos o alcances de trabajo a partir de notas, con precios, condiciones y un espacio para la firma.
- Consultar quién abrió o firmó tus documentos recientes y qué solicitudes siguen pendientes.
- Redactar un mensaje de seguimiento para que lo revises y lo envíes por tu cuenta.
- Preparar un PDF pequeño para firma. Para un archivo más grande, abre Matlack y cárgalo allí.
- Abrir el enlace de un borrador, comprobar los destinatarios y confirmar el envío.

El plugin no puede enviar, firmar ni eliminar un documento. Tú confirmas el envío en Matlack.

## Configuración

Necesitas una cuenta de Matlack. Añade el plugin y conecta Matlack cuando Claude te lo pida. El navegador abrirá Matlack para iniciar sesión y revisar los permisos. Puedes revocar el acceso desde la sección de aplicaciones de IA conectadas.

El servidor MCP está en `https://matlack.io/api/mcp`. Consulta la [guía del conector](https://matlack.io/mcp) para configurarlo en una herramienta compatible.

## Datos y límites

El plugin contiene instrucciones y se conecta al servidor de Matlack, operado por KMF Ventures. No ejecuta código local. Según lo que pidas, el conector puede transmitir el contenido y los precios de una propuesta, un PDF que elijas y los nombres y correos de los destinatarios. Consulta la política de privacidad desde [Matlack](https://matlack.io/).

Claude puede consultar las diez propuestas y las diez solicitudes de firma más recientes. Para cambiar un borrador, ábrelo en Matlack. El servicio está pensado para acuerdos comerciales habituales.

Licencia del plugin: [MIT](LICENSE). Contacto: hello@matlack.io.
