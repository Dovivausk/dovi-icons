# DOVI Icons - Notion Integration

50 PNG icons hosted on Vercel para usar como icons en Notion.

## Quick Setup

### 1. Subenlas URLs a Notion

Una vez deployado en Vercel, usa estas URLs en el icono de cada página:
```
https://dovi-icons.vercel.app/{filename}.png
```

Por ejemplo:
- https://dovi-icons.vercel.app/servicios.png
- https://dovi-icons.vercel.app/storytelling.png
- https://dovi-icons.vercel.app/brand-os.png

### 2. Para deployar en Vercel:

**Opción A: Automático (Recomendado)**
1. Ve a https://vercel.com/import
2. Selecciona este repo
3. Click "Deploy"
4. Listo en 30 segundos

**Opción B: CLI**
```bash
npm i -g vercel
vercel --prod
```

## Files

- **public/**: 50 archivos PNG
- **vercel.json**: Configuración de Vercel
- **package.json**: Metadata

## URLs después de deploy

```
https://dovi-icons.vercel.app/
```

Todas las imágenes estarán en:
```
https://dovi-icons.vercel.app/[nombre].png
```

## Notion Integration

En Notion, para cada página:
1. Click en el icono (página icon)
2. Selecciona "Upload an image"
3. Usa: `https://dovi-icons.vercel.app/[nombre-del-archivo].png`

Ejemplo:
- Servicios → https://dovi-icons.vercel.app/servicios.png
- Storytelling → https://dovi-icons.vercel.app/storytelling.png
- etc.

