# Sitio web RTGIS (rtgis.co)

Sitio estático: no necesita base de datos ni Supabase. El formulario envía el mensaje por WhatsApp o por correo.

## 1. Datos de contacto (ya configurados: WhatsApp 314 575 5364, rtgis.sas@gmail.com)
Abre `index.html`, busca casi al final este bloque y cambia los dos valores:

    const WHATSAPP = "57NUMERO";          // ej: 573001234567
    const CORREO   = "contacto@rtgis.co";

Cambia también el texto visible `[+57 NÚMERO]` en la sección Contacto.

## 2. Súbelo a GitHub
1. github.com > New repository > nombre `rtgis-web` > Create.
2. "uploading an existing file" > arrastra TODO el contenido de esta carpeta (index.html, vercel.json, robots.txt y la carpeta img) > Commit.

## 3. Publícalo en Vercel
1. vercel.com > Add New > Project > Import `rtgis-web`.
2. Framework Preset: Other. No cambies nada más > Deploy.
3. Queda en una dirección tipo `rtgis-web.vercel.app`.

## 4. Conecta el dominio rtgis.co
1. En el proyecto de Vercel: Settings > Domains > agrega `rtgis.co` y `www.rtgis.co`.
2. Vercel te muestra los registros DNS (A y CNAME). Créalos en el sitio donde está registrado el dominio.
3. El certificado HTTPS se activa solo cuando el DNS propaga (minutos a unas horas).

## Cambios futuros
Cada vez que edites un archivo en GitHub, Vercel publica la nueva versión automáticamente.
