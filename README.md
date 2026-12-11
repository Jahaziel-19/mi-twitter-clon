# Clon de Twitter con Autenticación y Rutas Protegidas

Proyecto React (Vite) que implementa un clon simplificado de Twitter con sistema de autenticación simulado y protección de rutas.

## Funcionalidades

- Registro/inicio de sesión simulado (usuario guardado en `localStorage`).
- Persistencia de sesión entre recargas.
- Línea de tiempo de tweets con `localStorage`.
- Publicar tweets y dar "me gusta".
- Ruta `/profile` protegida (requiere autenticación).
- Cierre de sesión.

## Estructura

```
mi-twitter-clon/
├── src/
│   ├── components/
│   │   ├── Tweet.jsx
│   │   ├── TweetList.jsx
│   │   └── TweetForm.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Profile.jsx
│   │   └── Login.jsx
│   └── App.jsx
└── package.json
```

## Instalación

```bash
npm install
npm run dev
```

## Rutas

- `/` — Home (línea de tiempo)
- `/login` — Inicio de sesión
- `/profile` — Perfil (protegida)
