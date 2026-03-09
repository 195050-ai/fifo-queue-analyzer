# 🟢 FIFO Queue Analyzer

![Version](https://img.shields.io/badge/version-1.0.0-7fff47?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-pure-orange?style=for-the-badge&logo=html5)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

Aplicación web interactiva para el análisis completo del algoritmo **FIFO (First In, First Out)** implementado como una Cola (Queue). Visualiza en tiempo real el comportamiento de la estructura, con métricas detalladas de rendimiento, historial de operaciones y estadísticas avanzadas.

---

## 📸 Capturas de Pantalla

### Vista Principal — Cola con elementos
![Cola activa](screenshots/fifo-active.png)

### Métricas en tiempo real
![Métricas](screenshots/fifo-metrics.png)

### Simulación automática
![Simulación](screenshots/fifo-simulation.png)

### Cola llena (Overflow)
![Overflow](screenshots/fifo-overflow.png)

---

## 🔬 ¿Qué es FIFO?

**FIFO** (First In, First Out) es la política de gestión de una **Cola (Queue)** donde el primer elemento en entrar es el primero en salir.

```
ENQUEUE →  [ E | D | C | B | A ]  → DEQUEUE
           REAR               FRONT
```

### Analogía real
Fila de un banco: el primero en llegar es el primero en ser atendido.

---

## ⚙️ Complejidad Algorítmica

| Operación | Tiempo | Espacio |
|-----------|--------|---------|
| **Enqueue** | **O(1)** | O(1) |
| **Dequeue** | **O(1)** | O(1) |
| **Peek / Front** | **O(1)** | O(1) |
| **Búsqueda** | O(n) | O(1) |
| **Espacio total** | — | **O(n)** |

---

## 📊 Métricas Medibles

La aplicación mide y muestra en tiempo real:

| Métrica | Descripción |
|---------|-------------|
| **Tamaño actual** | Elementos presentes en la cola |
| **Total de operaciones** | Enqueue + Dequeue realizados |
| **Enqueues realizados** | Inserciones exitosas |
| **Dequeues realizados** | Extracciones exitosas |
| **Operaciones fallidas** | Overflows + Underflows |
| **Puntero FRONT** | Valor en la cabeza de la cola |
| **Puntero REAR** | Valor en la cola de la cola |
| **Tiempo Enqueue promedio** | Media de tiempos de inserción |
| **Tiempo Dequeue promedio** | Media de tiempos de extracción |
| **Tiempo total acumulado** | Suma de todos los tiempos |
| **Throughput** | Operaciones por segundo |
| **Tiempo mínimo** | Operación más rápida registrada |
| **Tiempo máximo** | Operación más lenta registrada |
| **Utilización de capacidad** | % de llenado actual |
| **Tamaño máximo alcanzado** | Pico histórico de tamaño |
| **Overflows** | Intentos de insertar con cola llena |
| **Underflows** | Intentos de extraer con cola vacía |
| **Actividad reciente** | Gráfico de las últimas 10 ops |

---

## 🖥️ Características de la Aplicación

### Visualización
- Representación gráfica de nodos enlazados con flechas
- Punteros FRONT (verde) y REAR (ámbar) visibles
- Animaciones de entrada y salida de nodos
- Indicador de estado: VACÍA / ACTIVA / LLENA

### Controles
- **Enqueue**: Inserta un valor al REAR
- **Dequeue**: Extrae el valor del FRONT
- **Capacidad ajustable**: 5, 8, 12, 16 o sin límite
- **Simulación automática**: 10/20 ops aleatorias, llenar cola, stress test (50 ops)
- **Reset completo**: Reinicia todo el estado

### Panel de Registro
- Log cronológico con timestamp de cada operación
- Tipo de operación (ENQUEUE/DEQUEUE/ERROR)
- Tiempo exacto de ejecución en milisegundos

### Historial de Operaciones
- Tabla completa con todas las operaciones realizadas
- Tamaño antes y después de cada operación
- Estado (OK / ERROR) por operación

---

## 🚀 Instalación y Uso

### Opción 1: Abrir directamente (recomendado)
```bash
git clone https://github.com/[usuario]/fifo-queue-analyzer.git
cd fifo-queue-analyzer
# Abrir index.html en cualquier navegador moderno
```

### Opción 2: Con servidor local
```bash
# Python
python -m http.server 8080

# Node.js
npx serve .

# Luego: http://localhost:8080
```

**No requiere instalación de dependencias.** Funciona 100% offline.

---

## 📁 Estructura del Proyecto

```
fifo-queue-analyzer/
├── index.html          # Aplicación completa (sin dependencias)
├── README.md           # Este archivo
├── docs/
│   └── informe.docx    # Informe académico completo
└── screenshots/
    ├── fifo-active.png
    ├── fifo-metrics.png
    ├── fifo-simulation.png
    └── fifo-overflow.png
```

---

## 💻 Implementación FIFO

```javascript
class Node {
  constructor(val) {
    this.val  = val;
    this.next = null;
  }
}

class FIFOQueue {
  constructor(capacity = 8) {
    this.front    = null;   // Puntero al FRENTE (salida)
    this.rear     = null;   // Puntero al FONDO  (entrada)
    this.size     = 0;
    this.capacity = capacity;
  }

  isEmpty() { return this.size === 0; }
  isFull()  { return this.size >= this.capacity; }
  peek()    { return this.front ? this.front.val : null; }

  // O(1) — Insertar al REAR
  enqueue(val) {
    if (this.isFull()) return { ok: false, reason: 'OVERFLOW' };
    const t0   = performance.now();
    const node = new Node(val);
    if (!this.rear) {
      this.front = this.rear = node;       // Cola estaba vacía
    } else {
      this.rear.next = node;               // Enlazar al final
      this.rear = node;                    // Mover puntero REAR
    }
    this.size++;
    return { ok: true, elapsed: performance.now() - t0 };
  }

  // O(1) — Extraer del FRONT
  dequeue() {
    if (this.isEmpty()) return { ok: false, reason: 'UNDERFLOW' };
    const t0  = performance.now();
    const val = this.front.val;
    this.front = this.front.next;          // Mover puntero FRONT
    if (!this.front) this.rear = null;     // Si queda vacía
    this.size--;
    return { ok: true, val, elapsed: performance.now() - t0 };
  }
}
```

---

## 🎨 Tecnologías

- **HTML5** — Estructura semántica
- **CSS3** — Variables, Grid, Flexbox, animaciones, efecto scanline
- **JavaScript ES6+** — Clases, async/await, Performance API
- **Google Fonts** — IBM Plex Mono + Bebas Neue + DM Sans
- **Sin dependencias externas** de ejecución

---

## 📄 Licencia

MIT License — libre para uso académico y educativo.
