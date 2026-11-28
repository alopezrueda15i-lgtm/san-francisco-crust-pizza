# San Francisco Crust Pizza · Aplicación web de inteligencia comercial

## 1. Probar la aplicación

Abre `public/index.html` en Chrome o Edge actualizado. Todo el dashboard funciona sin instalar dependencias: los datos originales están incorporados al HTML, las operaciones son locales y la importación de archivos XLSX se realiza en el navegador. El asistente necesita un servidor configurado; no se simulan respuestas generativas. La opción «Copiar contexto» sirve para consultar externamente mientras no esté configurado, pero no sustituye al asistente integrado exigido por la práctica.

## 2. Publicar la aplicación COMPLETA (HTML + asistente)

Opción gráfica con GitHub y Netlify:

1. Crea un repositorio de GitHub y sube los elementos de esta carpeta manteniendo la estructura: `public/index.html`, `netlify/functions/assistant.mjs`, `netlify.toml`. Puedes crear los archivos y carpetas desde la interfaz de GitHub; no subas los Excel originales ni ninguna clave. El archivo de instrucciones es opcional.
2. En https://app.netlify.com/ crea un proyecto importando ese repositorio (Add new project / Import an existing project). Autoriza el acceso al repositorio. El archivo `netlify.toml` define el directorio de publicación y la función. No es necesario instalar dependencias ni introducir un comando de compilación.
3. En la configuración del proyecto, abre Environment variables. Añade `OPENAI_API_KEY` como secreto de servidor, con ámbito Functions si existe esa opción. Obtén una clave de un proyecto de API en https://platform.openai.com/api-keys. La API tiene facturación separada de la suscripción de ChatGPT. Opcional: configura `OPENAI_MODEL` con un modelo al que tenga acceso tu cuenta (predeterminado: `gpt-4.1-mini`). No compartas la clave con compañeros ni la pongas en el HTML o el repositorio.
4. Despliega (o vuelve a desplegar tras crear la variable). Copia la dirección HTTPS del proyecto que Netlify te proporcione, por ejemplo `https://nombre-elegido.netlify.app` (ejemplo, no es una dirección ya creada).
5. Abre el enlace en incógnito. Verifica que el dashboard aparece sin inicio de sesión y que el asistente confirma que el servicio está configurado y responde con datos del dashboard. Utiliza ese enlace en el documento de la práctica.

Alternativa por terminal, desde la carpeta raíz extraída, si tienes Node.js instalado:

```
npx netlify-cli login
npx netlify-cli init
```

Configura el secreto en la interfaz de Netlify como se indica arriba (es preferible a escribirlo en el historial del terminal). Luego ejecuta:

```
npx netlify-cli deploy --prod
```

Comprueba que el despliegue contiene tanto la carpeta `public` como la función de servidor y copia la URL de producción. Si solo arrastras el HTML a un alojamiento estático, el dashboard funcionará pero **no** la IA integrada.

Referencias oficiales:
- https://docs.netlify.com/manage/projects/add-new-project/
- https://docs.netlify.com/build/functions/get-started/
- https://docs.netlify.com/build/functions/environment-variables/
- https://developers.openai.com/api/reference/resources/responses/methods/create

## 3. Validación de la práctica

Con los tres archivos originales y sin filtros deben obtenerse los siguientes resultados, calculados dinámicamente:

- Ventas: 1.357.881,66 USD; utilidad bruta: 813.713,76 USD; margen: 59,93 % (corrección del redondeo del prompt original); coste: 544.167,90 USD.
- Ticket promedio: 29,58 USD; transacciones: 45.900; clientes compradores únicos: 1.000; unidades: 91.449; referencias: 44; ciudades: 4; sucursales: 8.
- Cobertura de datos: 01/01/2024–28/12/2025. La comparación inicial usa del 1 de enero al 28 de diciembre de ambos años.
- Prueba filtros combinados, ordenación de tablas, cambio de granularidad y carga de los tres archivos. Una importación inválida debe conservar los datos anteriores.
- Para el vídeo, carga un archivo de ventas válido con menos registros para evidenciar que cambian los indicadores y luego restaura la base original.
- El navegador no conserva los nombres, sexo, edad, dirección ni fechas personales de clientes. Los identificadores de cliente son códigos de relación seudónimos: si el caso contiene datos reales, verifica autorización para publicarlos antes de desplegar. No se suben los Excel al servidor con la importación local.
- Los datos importados solo afectan a la pestaña/sesión actual; al recargar vuelve el conjunto original. Se interpreta cada VentaID como una transacción. Los datos históricos de la tabla clientes se distinguen de los indicadores del período seleccionado.

## 4. Seguridad y coste

La función llama realmente a la API de OpenAI, con los indicadores agregados, y mantiene la clave en el servidor. No se ha probado una respuesta del modelo en vivo porque requiere una cuenta API configurada. La comprobación de disponibilidad verifica que existe la variable, no que haya saldo ni acceso al modelo. Limita el gasto y el uso de la clave con un proyecto dedicado y controles de cuota/uso del proveedor; una URL pública permite que visitantes realicen consultas que pueden generar costes. Antes de entregar, confirma saldo, modelo, funcionamiento de la URL y que el alojamiento no tenga protección de acceso. La publicación real requiere una cuenta de alojamiento; el proyecto no está desplegado por sí solo.
