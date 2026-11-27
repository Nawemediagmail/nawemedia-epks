# DJ B-SIDE — previsualización NAWEMEDIA

1. Extraer el ZIP y abrir `djs/dj-b-side/index.html`. También se puede servir con `python3 -m http.server 8000 --directory djs/dj-b-side`.
2. El engranaje abre el editor local. Guardar afecta este navegador; exportar genera un HTML portable junto con `assets/`. `epk-data.json` es un snapshot inicial; el render consume los datos embebidos.
3. El repo existente usa el `vercel.json` raíz. `vercel-rewrites-propuestos.json` contiene cuatro entradas para agregar al array existente (no reemplazar el archivo), primero assets y luego el HTML. No se aplicaron rutas, DNS ni deploy.
4. La sincronización de Supabase no está conectada. Antes de incorporarla, probar la integración con autenticación del editor y permisos por slug, sin copiar contraseñas del demo ni habilitar escrituras anónimas.
5. El logo JPEG adjunto es completamente negro; se usa marca tipográfica. Los sets son enlaces externos hasta validar los embeds. La foto HD enlaza a la carpeta recibida y su acceso público se debe verificar antes de producción.
