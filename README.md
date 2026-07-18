# Task-List-App - Lista de Tareas

Una aplicación moderna de gestión de tareas desarrollada con React, TypeScript y Vite. Utiliza el patrón `useReducer` para la gestión del estado, persistencia con `localStorage`, y componentes UI de shadcn/ui.

## � Demo en vivo

Puedes ver la aplicación en funcionamiento aquí: [Task List App Demo](https://task-list-app-vanessaosorio.netlify.app/)

## �🚀 Características

- ✅ Agregar, marcar como completada y eliminar tareas
- 📊 Visualización de progreso en tiempo real
- 💾 Persistencia automática en localStorage
- 🎨 Interfaz moderna con shadcn/ui y Tailwind CSS
- 🔒 Validación de datos con Zod
- ⚡ Estado gestionado con useReducer
- 📱 Diseño responsivo


## 🛠️ Tecnologías

- **React 19.2.0** - Biblioteca UI
- **TypeScript 5.9.3** - Tipado estático
- **Vite 7.2.4** - Build tool y dev server
- **Tailwind CSS 4.1.18** - Framework CSS
- **shadcn/ui** - Componentes UI reutilizables
- **Lucide React** - Iconos
- **Zod 4.3.6** - Validación de esquemas
- **Radix UI** - Componentes accesibles

## 📦 Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/vanessa-osorio-dev/task-list-app.git
cd tasl-list-app
```

2. Instala las dependencias:
```bash
npm install
```

3. Inicia el servidor de desarrollo:
```bash
npm run dev
```

4. Abre [http://localhost:5173](http://localhost:5173) en tu navegador

## 🎯 Uso

### Agregar una tarea
- Escribe la tarea en el campo de texto
- Presiona `Enter` o haz clic en el botón `+`

### Marcar tarea como completada
- Haz clic en el checkbox de la tarea

### Eliminar una tarea
- Haz clic en el icono de basura de la tarea

### Ver progreso
- La barra de progreso muestra el porcentaje de tareas completadas
- Se muestra automáticamente cuando hay tareas

## 📁 Estructura del Proyecto

```
task-list-app/
├── src/
│   ├── components/
│   │   └── ui/              # Componentes shadcn/ui
│   ├── reducer/
│   │   └── tasksReducer.ts  # Lógica de estado con useReducer
│   ├── TaskApp.tsx          # Componente principal
│   ├── main.tsx             # Entry point
│   └── index.css            # Estilos globales
├── public/                  # Archivos estáticos
├── components.json          # Configuración shadcn/ui
├── package.json             # Dependencias
├── tsconfig.json            # Configuración TypeScript
├── vite.config.ts           # Configuración Vite
└── tailwind.config.js       # Configuración Tailwind
```

## 🏗️ Arquitectura

### Gestión de Estado
La aplicación utiliza `useReducer` para gestionar el estado de las tareas:

- **TaskState**: Contiene `todos`, `length`, `completed`, `pending`
- **TaskAction**: Define las acciones disponibles (`ADD_TODO`, `TOGGLE_TODO`, `DELETE_TODO`)
- **taskReducer**: Función pura que maneja las transiciones de estado
- **getTasksInitialState**: Inicializa el estado desde localStorage con validación Zod

### Validación
- **Zod** valida los datos recuperados de localStorage
- Previene errores por datos corruptos o manipulados

## 📜 Scripts Disponibles

```bash
npm run dev      # Inicia servidor de desarrollo
npm run build    # Compila para producción

```

## 🔧 Configuración

### shadcn/ui
Los componentes UI están configurados en `components.json`:
- Style: New York
- Base color: Neutral
- CSS variables: enabled

### TypeScript
Configurado con modo estricto para máxima seguridad de tipos.



## 🔗 Recursos

- [Documentación de React](https://react.dev/)
- [Documentación de TypeScript](https://www.typescriptlang.org/)
- [Documentación de Vite](https://vitejs.dev/)
- [Documentación de shadcn/ui](https://ui.shadcn.com/)
- [Documentación de Tailwind CSS](https://tailwindcss.com/)
- [Documentación de Zod](https://zod.dev/)

---

