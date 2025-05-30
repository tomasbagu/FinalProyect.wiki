# VIVO+ — Sumamos vida a tus días 🩺🎮

**VIVO+** es una aplicación móvil construida con **React Native + Expo** que conecta a cuidadores familiares o profesionales con adultos mayores, facilitando:

- Registro de pacientes y sus datos de salud  
- Gestión de medicamentos, dosis y recordatorios  
- Registro de presión arterial, glucosa, peso, etc.  
- Programación de citas médicas  
- Asignación de juegos cognitivos para ejercitar la mente  
- Botón de emergencia disponible en todo momento  

La inspiración nace del cuidado diario de mi abuela de 96 años y del deseo de ofrecer un envejecimiento digno, seguro y activo.

## Instalación y primeros pasos

### Requisitos

- Node ≥ 18  
- Expo CLI  
- Yarn o npm  
- Dispositivo Android/iOS o emulador

### Clonar y ejecutar

```bash
git clone https://github.com/tomasbagu/FinalProyect.git
yarn            # o npm install
expo start      # corre Metro Bundler
```


# Estructura del proyecto
```bash
FINALPROYECT/
├─ .expo/
├─ .vscode/
├─ android/
├─ app.json
├─ app/                # Código fuente principal
│  ├─ (app)/           # Rutas de Expo Router
│  │  ├─ auth/
│  │  │  ├─ _layout.tsx
│  │  │  └─ index.tsx
│  │  ├─ adulto/
│  │  │  ├─ _layout.tsx
│  │  │  ├─ ColorGame.tsx
│  │  │  ├─ ColorSequence.tsx
│  │  │  ├─ index.tsx
│  │  │  ├─ mainElder.tsx
│  │  │  ├─ MemoryGame.tsx
│  │  │  └─ NumberGame.tsx
│  │  ├─ cuidador/
│  │  │  ├─ appointments.tsx
│  │  │  ├─ assignGame.tsx
│  │  │  ├─ editPatient.tsx
│  │  │  ├─ healthRecords.tsx
│  │  │  └─ medications.tsx
│  │  ├─ patientDetail/
│  │  │  └─ [id].tsx
│  │  ├─ _layout.tsx
│  │  ├─ addPatient.tsx
│  │  ├─ caregiver.tsx
│  │  └─ index.tsx
│  └─ assets/       
├─ components/       
├─ constants/      
├─ context/            # React Context
│  ├─ AuthContext.tsx
│  └─ CareContext.tsx
├─ hooks/              
├─ utils/            #FireBase y API  
├─ scripts/            
├─ node_modules/
└─ .gitignore
```

# Arquitectura técnica

| Capa            | Tecnología                  | Descripción                                           |
| --------------- | --------------------------- | ----------------------------------------------------- |
| Presentación    | React Native + Expo Router  | UI declarativa, navegación basada en archivos y rutas |
| Estado global   | React Context + useReducer  | Auth, pacientes, salud, juegos                        |
| Persistencia    | Firebase Auth + Firestore   | Autenticación y base de datos en tiempo real          |
| Notificaciones  | Expo Push Notifications     | Recordatorios de medicación y citas                   |
| Mini-juegos     | Módulo `app/(app)/adulto`   | Juegos cognitivos offline escritos en TypeScript      |

## 👥 Roles y flujos de usuario

### Cuidador

1. Registra su cuenta y accede.  
2. Añade uno o más pacientes.  
3. Asigna medicamentos, citas y juegos.  
4. Monitorea registros de salud y recibe alertas.  

### Paciente (Adulto mayor)

1. Inicia sesión con interfaz simplificada.  
2. Juega los retos cognitivos asignados.  
3. Confirma la toma de medicamentos.  
4. Puede activar el botón de emergencia.  


## 🔧 Módulos principales

- **Medicamentos** 💊  
  - CRUD de fármacos, dosis y frecuencia  
  - Recordatorios push automatizados  

- **Citas médicas** 🩺  
  - Agenda mensual  
  - Detalles de doctor, clínica y notas  

- **Registros de salud** 📈  
  - Registro de presión, glucosa, peso  
  - Gráficas históricas  

- **Juegos cognitivos** 🧠  
  - Memory, ColorGame, NumberGame y más  
  - Progreso guardado  

- **Emergencias** 🚨  
  - Botón de emergencia persistente  
  - Notificación automática al cuidador  



