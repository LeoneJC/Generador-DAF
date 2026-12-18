# Generador DAF

Aplicaciones de escritorio para Windows que generan informes DAF a partir de un acta de inspeccion y una orden de inspeccion en PDF.

## Descargas

- `dist/GeneradorDAF.exe`: version que analiza el acta mediante OpenAI. Requiere una API key de OpenAI, guardada con proteccion de Windows DPAPI.
- `dist/GeneradorDAF_Gratis.exe`: version que analiza el acta localmente, sin consumo de API.

Ambas versiones conservan las ediciones y anotaciones visibles del PDF en la imagen insertada en Word y mantienen el titulo "Foto del acta" junto a su imagen.

## Uso

1. Descarga el ejecutable deseado desde `dist`.
2. Abre la aplicacion en Windows.
3. Selecciona el acta y la orden de inspeccion en PDF.
4. Elige donde guardar el documento Word generado.

Windows puede mostrar una advertencia de SmartScreen porque los ejecutables no estan firmados digitalmente.
