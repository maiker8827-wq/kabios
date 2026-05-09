# Kabios - Multi-role Platform

Kabios es una plataforma multi-rol construida con Next.js 15, TypeScript, Tailwind CSS, ShadCN UI y Firebase.

## Características

- **Roles**: Cliente, Proveedor, Administración
- **Autenticación**: Firebase Authentication
- **Base de datos**: Firestore
- **Almacenamiento**: Firebase Storage
- **Hosting**: Firebase App Hosting

## Tecnologías

- **Frontend**: Next.js 15 + TypeScript + React 19
- **Estilos**: Tailwind CSS + ShadCN UI
- **Backend**: Firebase (Auth, Firestore, Storage)
- **Hosting**: Firebase App Hosting

## Instalación

```bash
npm install
```

## Desarrollo

```bash
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## Build

```bash
npm run build
npm run start
```

## Estructura del Proyecto

```
src/
├── app/              # App Router páginas y rutas
├── components/       # Componentes reutilizables
├── firebase/         # Configuración y hooks de Firebase
└── lib/              # Tipos y utilidades
```

## Variables de Entorno

Crea un archivo `.env.local`:

```
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

## Licencia

MIT
