# 💱 Conversor de Monedas

<div align="center">
  <img alt="Currency Exchange" width="200px" height="200px" src="./img/pngwing.com.png">
  
  [![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
  [![API](https://img.shields.io/badge/API-ExchangeRate--API-blue.svg)](https://www.exchangerate-api.com/)
  [![Status](https://img.shields.io/badge/Status-Activo-green.svg)]()
</div>

## 📋 Descripción

Aplicación de consola desarrollada en **Java 17** para convertir entre diferentes monedas de forma rápida y precisa. Forma parte del programa **ONE-Backend** de Oracle y Alura. La aplicación consume la API de [ExchangeRate-API](https://www.exchangerate-api.com/) para obtener tasas de cambio actualizadas en tiempo real.

## ✨ Características Principales

- 🔄 **Conversión en tiempo real**: Tasas de cambio actualizadas
- 📝 **Lista personalizable**: Agrega o elimina monedas según tus necesidades
- 📊 **Historial de conversiones**: Mantén un registro de todas tus operaciones
- 🌍 **Amplio catálogo**: Soporte para múltiples monedas internacionales
- 🎯 **Interfaz intuitiva**: Menú fácil de navegar

## 🚀 Funcionalidades

### Menú Principal
```
1. 💸 Hacer conversión de moneda
2. 📋 Ver listado actual de monedas
3. ➕ Agregar una moneda al listado
4. ➖ Eliminar una moneda del listado
5. 📈 Ver historial de conversiones
7. 🚪 Salir
```

### 💸 1. Conversión de Monedas

Proceso paso a paso para convertir entre monedas:

1. **Seleccionar moneda origen**: Elige de tu lista personalizada
2. **Seleccionar moneda destino**: Define la moneda de conversión
3. **Ingresar monto**: Especifica la cantidad a convertir
4. **Obtener resultado**: Visualiza la conversión con detalles completos

**Ejemplo de conversión:**
```
🔄 Conversión realizada:
   20,000 COP → 4.61 USD
   Tasa de cambio: 1 COP = 0.00023 USD
   Fecha: 19/08/2025 14:30
```

### 📋 2. Gestión de Lista de Monedas

**Lista inicial por defecto:**
- 🇦🇷 ARS - Peso Argentino
- 🇧🇴 BOB - Boliviano Boliviano  
- 🇧🇷 BRL - Real Brasileño
- 🇨🇱 CLP - Peso Chileno
- 🇨🇴 COP - Peso Colombiano
- 🇺🇸 USD - Dólar Estadounidense

### ➕ 3. Agregar Monedas

- Acceso a catálogo completo de monedas disponibles
- Validación automática para evitar duplicados
- Actualización inmediata de tu lista personalizada

### ➖ 4. Eliminar Monedas

- Eliminación selectiva de monedas no utilizadas
- Protección automática: mínimo 2 monedas requeridas
- Confirmación antes de eliminar

### 📈 5. Historial de Conversiones

Mantén un registro detallado de todas tus conversiones:
- Fecha y hora de cada operación
- Monedas utilizadas (origen → destino)
- Montos y tasas de cambio aplicadas
- Organización cronológica (más reciente primero)

## 🛠️ Configuración del Entorno

### Prerrequisitos

- ☕ **Java 17** o superior
- 🌐 Conexión a internet
- 🔑 API Key de ExchangeRate-API (gratuita)

### Instalación Paso a Paso

#### 1. Obtener API Key

1. Visita [ExchangeRate-API](https://www.exchangerate-api.com/)
2. Regístrate con tu email (es gratuito)
3. Copia tu API Key personal

#### 2. Configurar el Proyecto

1. **Clonar o descargar** este repositorio
2. **Abrir en tu IDE** preferido (recomendado: IntelliJ IDEA)
3. **Configurar variable de entorno:**

   **En IntelliJ IDEA:**
   - Click derecho en `src/Main.java`
   - Seleccionar `More run/debug` → `Modify run configuration...`
   - En "Environment variables" agregar:
     - **Nombre:** `EXCHANGE-API-KEY`
     - **Valor:** Tu API Key obtenida

   **En otros IDEs o terminal:**
   ```bash
   export EXCHANGE-API-KEY=tu_api_key_aqui
   ```

#### 3. Ejecutar la Aplicación

```bash
javac src/Main.java
java src.Main
```

## 🔧 Arquitectura Técnica

### Estructura del Proyecto
```
src/
├── Main.java              # Punto de entrada principal
├── models/               # Modelos de datos
├── services/            # Lógica de negocio
├── utils/              # Utilidades y helpers
└── config/            # Configuraciones
```

### API Integration

**Endpoints utilizados:**

- **Conversión:** `GET https://v6.exchangerate-api.com/v6/{API_KEY}/pair/{base}/{target}`
- **Lista de códigos:** `GET https://v6.exchangerate-api.com/v6/{API_KEY}/codes`

**Ejemplo de respuesta:**
```json
{
  "result": "success",
  "base_code": "COP",
  "target_code": "USD",
  "conversion_rate": 0.00023,
  "conversion_result": 4.61
}
```

## 📊 Casos de Uso

- **Viajeros**: Conversión rápida para presupuestos de viaje
- **Comercio internacional**: Cálculos de costos en diferentes monedas  
- **Estudiantes**: Aprendizaje de programación con APIs reales
- **Desarrolladores**: Ejemplo de integración con APIs externas

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Si tienes ideas para mejorar la aplicación:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request


<div align="center">
  <p>⭐ Si te gustó este proyecto, ¡no olvides darle una estrella!</p>
</div>