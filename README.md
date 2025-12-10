# Travel Assist Form

Formulario en varios pasos (multi-step form) construido con React para simular el flujo de
apoyo a pasajeros que tuvieron un problema con su vuelo. No tiene backend: es una demo de
UX de formularios, validaciones y resumen final.

## 🌐 Demo local

```bash
npm install
npm run dev
```

Luego abre el enlace que indica la terminal (por defecto `http://localhost:5173`).

## 🧰 Stack

- React
- Vite
- CSS puro (sin frameworks)
- JavaScript

## ✨ Funcionalidades

- Flujo en 4 pasos:
  1. Datos del pasajero
  2. Información del vuelo
  3. Tipo de problema
  4. Resumen y confirmación
- Validaciones básicas por paso (campos obligatorios y mensajes de error).
- Resumen final de la solicitud antes de "enviar".
- Posibilidad de reiniciar el formulario y empezar de nuevo.
- Componentes separados por responsabilidad (stepper, pasos, resumen, etc.).

## 🧑‍💻 Cómo usar este repositorio

Puedes clonar este proyecto y adaptarlo a otros flujos de negocio:

- Onboarding de usuarios.
- Formulario de registro para un evento o programa.
- Flujos de soporte o reclamos en contextos distintos a aerolíneas.