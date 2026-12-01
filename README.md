# TechSupport AI — Next.js 16

Interfaz de asistente web para soporte técnico. Incluye respuestas locales de demostración y una Server Action para el formulario de contacto.

## Requisitos
- Node.js 20.9 o superior (recomendado: versión LTS vigente compatible con Next 16)
- npm

## Instalación
```bash
npm install
npm run dev
```
Abre http://localhost:3000

## Estructura
```text
app/
  actions.ts              # Server Action del formulario
  globals.css
  layout.tsx
  page.tsx
components/
  chat-interface.tsx      # Estado del chat y respuestas demo
  chat-message.tsx        # Mensaje reutilizable (props tipadas)
  chat-sidebar.tsx        # Barra lateral reutilizable (props tipadas)
  contact-form.tsx        # Formulario conectado a Server Action
  ui/
    button.tsx
    input.tsx
    textarea.tsx
lib/
  utils.ts
```

## Conectar un modelo de IA
El punto de sustitución está en `components/chat-interface.tsx`, en `getDemoReply()` y en `sendMessage()`. Crea una ruta servidor, por ejemplo `app/api/chat/route.ts`, que reciba el historial y consulte el proveedor de IA desde el servidor. Después reemplaza la respuesta local por un `fetch("/api/chat", ...)` desde el cliente.

No coloques claves API en componentes cliente ni en variables `NEXT_PUBLIC_*`. Usa una variable privada como `OPENAI_API_KEY` en `.env.local` y valida la entrada en el servidor.

## Server Action
`app/actions.ts` contiene `contactSupportAction`. Valida correo y descripción en el servidor. Actualmente solo registra el caso en consola en modo demo; sustituye ese bloque por persistencia en una base de datos o integración con tu mesa de ayuda.

## Componentes reutilizables
- `ChatSidebar`: recibe `conversations`, `onNewChat`, `onSelect`, `mobileOpen`, `onClose`.
- `ChatMessage`: recibe un `message` tipado.
- `Button`, `Input`, `Textarea`: componentes UI reutilizables con props tipadas.

## Verificación
```bash
npm run lint
npm run build
```
