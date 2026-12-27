# VibeWabe

Reproductor de música web. Cada usuario sube sus canciones con su portada, las escucha y guarda las que le gustan.

**[Ver la aplicación](https://vibe-wabe-olive.vercel.app)** · [Código del backend](https://github.com/CopyCatMe/VibeWabe-PFinal-Backend)

## Qué hace

- Registro e inicio de sesión.
- Subida de canciones en MP3 con su imagen.
- Reproductor con barra de progreso y volumen.
- Me gusta en las canciones y lista de favoritas.
- Secciones de canciones recientes, propias y con más me gusta.
- Menú propio para móvil.

## Tecnologías

- React 19, React Router y Vite
- Tailwind CSS 4
- Cloudinary para guardar el audio y las imágenes
- API propia con Next.js y MongoDB, en el [repositorio del backend](https://github.com/CopyCatMe/VibeWabe-PFinal-Backend)

## Instalación

Necesitas Node.js y tener el backend en marcha.

```bash
git clone https://github.com/CopyCatMe/VibeWabe-PFinal.git
cd VibeWabe-PFinal
npm install
```

Crea un archivo `.env`:

```env
VITE_API_URL=http://localhost:3000
VITE_CLIENT_API_KEY=la_misma_clave_que_en_el_backend
```

Y arranca:

```bash
npm run dev
```

Las canciones se suben a una cuenta de Cloudinary. Para usar la tuya, cambia `cloud_name` y `preset_name` en `src/components/ModalAdd.jsx`.

## Dónde está cada cosa

- `src/pages`: inicio de sesión, registro y página no encontrada
- `src/components`: menús, secciones, reproductor y subida de canciones
- `src/lib`: controles del reproductor y llamadas a la API
- `src/context`: la sesión del usuario

## Autor

Antonio Priego López · [github.com/CopyCatMe](https://github.com/CopyCatMe)
