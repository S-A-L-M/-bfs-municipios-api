# 🗺️ BFS Municipios - Costa Atlántica

<div align="center">

![BFS Algorithm](https://img.shields.io/badge/Algorithm-BFS-6366f1?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.0+-000000?style=for-the-badge&logo=flask&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Aplicación web para encontrar rutas óptimas entre municipios de la Costa Atlántica colombiana utilizando el algoritmo de Búsqueda en Amplitud (BFS)**

[Demo en Vivo](#) • [Documentación](#-características) • [Instalación](#-instalación)

</div>

---

## 📸 Preview

<div align="center">
  <img src="screenshot.png" alt="BFS Municipios Preview" width="800px">
</div>

> **Nota:** Agrega una captura de pantalla de tu aplicación como `screenshot.png` en la raíz del proyecto

---

## 🎯 Características

- ✅ **Algoritmo BFS optimizado** para encontrar la ruta más corta
- 🗺️ **9 municipios** de la Costa Atlántica conectados
- 🎨 **Interfaz moderna** con diseño dark elegante
- 📱 **Responsive design** - funciona en todos los dispositivos
- ⚡ **API RESTful** para integración con otros servicios
- 🔍 **Visualización clara** del recorrido y nodos visitados
- 🚀 **Rendimiento optimizado** con arquitectura modular

---

## 🗺️ Municipios Disponibles

La aplicación incluye los siguientes municipios del Atlántico: Barranquilla, Soledad, Santo Tomás, Palmar, Baranoa, Puerto Colombia, Sabanagrande, Malambo y Galapa.

**Grafo de Conexiones:**
```
Barranquilla ── Soledad ── Malambo
     │            │           │
Puerto Colombia  Sabanagrande  Galapa
                  │    │       │
              Santo   Palmar  Baranoa
              Tomás
```

---

## 🚀 Instalación

### Prerrequisitos

- Python 3.8 o superior
- pip (gestor de paquetes de Python)

### Pasos

1. **Clonar el repositorio**
```bash
git clone https://github.com/tu-usuario/bfs-municipios.git
cd bfs-municipios
```

2. **Crear entorno virtual** (recomendado)
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

3. **Instalar dependencias**
```bash
pip install -r requirements.txt
```

4. **Ejecutar la aplicación**
```bash
python app.py
```

5. **Abrir en el navegador**
```
http://localhost:5000
```

---

## 📦 Dependencias
```txt
Flask==2.3.0
flask-cors==4.0.0
Werkzeug==2.3.0
```

---

## 🏗️ Estructura del Proyecto
```
BFS-MUNICIPIOS-API/
│
├── src/
│   ├── routes/
│   │   └── graph.py              # Rutas de la API
│   └── services/
│       └── graph_service.py      # Lógica del algoritmo BFS
│
├── static/
│   ├── css/
│   │   └── style.css             # Estilos modernos
│   └── js/
│       └── app.js                # Lógica del frontend
│
├── templates/
│   └── index.html                # Interfaz de usuario
│
├── app.py                        # Punto de entrada
├── requirements.txt              # Dependencias
├── LICENSE                       # Licencia MIT
└── README.md                     # Documentación
```

---

## 🔌 API Endpoints

### 1. Obtener todos los municipios
```http
GET /api/municipios
```

**Respuesta:**
```json
{
  "success": true,
  "data": ["Barranquilla", "Soledad", "Santo Tomas", "Palmar", "Baranoa", 
           "Puerto Colombia", "Sabanagrande", "Malambo", "Galapa"],
  "total": 9
}
```

### 2. Obtener grafo completo
```http
GET /api/grafo
```

**Respuesta:**
```json
{
  "success": true,
  "data": {
    "Barranquilla": ["Soledad", "Puerto Colombia", "Galapa"],
    "Soledad": ["Barranquilla", "Malambo", "Sabanagrande"],
    "Santo Tomas": ["Sabanagrande", "Palmar"],
    "Palmar": ["Santo Tomas", "Sabanagrande"],
    "Baranoa": ["Sabanagrande", "Galapa"],
    "Puerto Colombia": ["Barranquilla"],
    "Sabanagrande": ["Soledad", "Santo Tomas", "Palmar", "Baranoa"],
    "Malambo": ["Soledad", "Galapa"],
    "Galapa": ["Barranquilla", "Malambo", "Baranoa"]
  }
}
```

### 3. Buscar ruta óptima
```http
POST /api/buscar-ruta
Content-Type: application/json

{
  "origen": "Baranoa",
  "destino": "Barranquilla"
}
```

**Respuesta exitosa:**
```json
{
  "success": true,
  "ruta": ["Baranoa", "Galapa", "Barranquilla"],
  "distancia": 2,
  "visitados": ["Baranoa", "Sabanagrande", "Galapa", "Barranquilla"],
  "mensaje": "Baranoa → Galapa → Barranquilla"
}
```

**Respuesta de error:**
```json
{
  "success": false,
  "error": "No existe ruta entre los municipios seleccionados",
  "visitados": ["Baranoa", "Sabanagrande", "Galapa"]
}
```

---

## 🧠 Algoritmo BFS

### ¿Cómo funciona?

El algoritmo de **Búsqueda en Amplitud (Breadth-First Search)** explora el grafo nivel por nivel:

1. **Inicio**: Comienza desde el nodo origen
2. **Exploración**: Visita todos los vecinos inmediatos
3. **Cola**: Usa una estructura FIFO para procesar nodos
4. **Marca**: Registra nodos visitados para evitar ciclos
5. **Encuentra**: Retorna la ruta más corta al destino

### Pseudocódigo
```python
def buscar_ruta_bfs(origen, destino):
    cola = deque([(origen, [origen])])
    visitados = {origen}
    
    while cola:
        actual, camino = cola.popleft()
        
        for vecino in grafo[actual]:
            if vecino not in visitados:
                visitados.add(vecino)
                nuevo_camino = camino + [vecino]
                
                if vecino == destino:
                    return nuevo_camino
                
                cola.append((vecino, nuevo_camino))
    
    return None  # No hay ruta
```

### Complejidad

| Aspecto | Complejidad |
|---------|-------------|
| **Tiempo** | O(V + E) |
| **Espacio** | O(V) |

Donde:
- **V** = Número de vértices (municipios)
- **E** = Número de aristas (conexiones)

### Ventajas del BFS

✅ **Garantiza la ruta más corta** en grafos no ponderados  
✅ **Fácil de implementar** y entender  
✅ **Eficiente** para exploración nivel por nivel  
✅ **Completo** - siempre encuentra solución si existe  

---

## 💻 Uso

### Interfaz Web

1. **Selecciona** el municipio de origen del menú desplegable
2. **Selecciona** el municipio de destino
3. **Click** en "Buscar Ruta Óptima"
4. **Visualiza** los resultados:
   - 📊 Distancia total (número de conexiones)
   - 🛣️ Recorrido completo paso a paso
   - 👁️ Todos los nodos explorados por el algoritmo

### Integración con la API (Python)
```python
import requests

# Configuración
API_URL = "http://localhost:5000/api/buscar-ruta"

# Datos de búsqueda
payload = {
    "origen": "Soledad",
    "destino": "Puerto Colombia"
}

# Realizar petición
response = requests.post(API_URL, json=payload)
data = response.json()

# Mostrar resultados
if data['success']:
    print(f"✅ Ruta encontrada!")
    print(f"📍 Recorrido: {data['mensaje']}")
    print(f"📏 Distancia: {data['distancia']} conexiones")
    print(f"🔍 Nodos visitados: {', '.join(data['visitados'])}")
else:
    print(f"❌ Error: {data['error']}")
```

### Integración con JavaScript/Fetch
```javascript
const buscarRuta = async (origen, destino) => {
    try {
        const response = await fetch('http://localhost:5000/api/buscar-ruta', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({ origen, destino })
        });
        
        const data = await response.json();
        
        if (data.success) {
            console.log('Ruta:', data.ruta);
            console.log('Distancia:', data.distancia);
        } else {
            console.error('Error:', data.error);
        }
    } catch (error) {
        console.error('Error de conexión:', error);
    }
};

// Ejemplo de uso
buscarRuta('Barranquilla', 'Santo Tomas');
```

---

## 🎨 Tecnologías

<div align="center">

| Backend | Frontend | Algoritmo |
|---------|----------|-----------|
| ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) | ![HTML5](https://img.shields.io/badge/-HTML5-E34F26?style=flat&logo=html5&logoColor=white) | BFS |
| ![Flask](https://img.shields.io/badge/-Flask-000000?style=flat&logo=flask&logoColor=white) | ![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=flat&logo=css3&logoColor=white) | Grafos |
| ![REST API](https://img.shields.io/badge/-REST_API-009688?style=flat&logo=fastapi&logoColor=white) | ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | Estructuras de Datos |

</div>

### Stack Detallado

**Backend:**
- Python 3.8+
- Flask 2.3.0 (Framework web)
- Flask-CORS (Manejo de CORS)
- Collections.deque (Cola para BFS)

**Frontend:**
- HTML5 semántico
- CSS3 con variables y animaciones
- JavaScript ES6+ (Fetch API, async/await)
- Google Fonts (Inter)

**Algoritmos:**
- BFS (Breadth-First Search)
- Estructuras de datos: Cola, Conjunto, Diccionario

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Para cambios importantes:

1. **Fork** el proyecto
2. Crea una **rama** para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. **Commit** tus cambios (`git commit -m 'Add: nueva funcionalidad increíble'`)
4. **Push** a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un **Pull Request**

### Guía de Contribución

- Sigue las convenciones de código existentes
- Escribe tests para nuevas funcionalidades
- Actualiza la documentación según sea necesario
- Usa commits descriptivos (convención: `tipo: descripción`)
  - `feat:` nueva funcionalidad
  - `fix:` corrección de bugs
  - `docs:` cambios en documentación
  - `style:` formateo, punto y coma, etc.
  - `refactor:` refactorización de código

---

## 📝 Roadmap

### Próximas Funcionalidades

- [ ] 🗺️ Agregar más municipios de la región
- [ ] 📊 Implementar algoritmo de Dijkstra con distancias reales
- [ ] 🎨 Visualización gráfica interactiva del grafo con D3.js
- [ ] 📄 Export de resultados a PDF/CSV
- [ ] 🌓 Toggle entre modo oscuro/claro
- [ ] 📜 Historial de búsquedas guardado
- [ ] 🌍 Integración con Google Maps
- [ ] 🔄 Comparación entre múltiples rutas
- [ ] 📱 Progressive Web App (PWA)
- [ ] 🧪 Tests unitarios y de integración

### Mejoras Técnicas

- [ ] Cache de búsquedas frecuentes
- [ ] Rate limiting en API
- [ ] Autenticación JWT
- [ ] Base de datos para persistencia
- [ ] Docker containerización
- [ ] CI/CD con GitHub Actions

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
```
MIT License - Copyright (c) 2025
```

---

## 👨‍💻 Autor

**Tu Nombre**

- 🌐 GitHub: [@tu-usuario](https://github.com/tu-usuario)
- 💼 LinkedIn: [Tu Perfil](https://linkedin.com/in/tu-perfil)
- 📧 Email: tu-email@ejemplo.com
- 🐦 Twitter: [@tu-usuario](https://twitter.com/tu-usuario)

---

## 🙏 Agradecimientos

- Algoritmo BFS basado en teoría de grafos y estructuras de datos
- Datos de conectividad: Departamento del Atlántico, Colombia
- Inspiración: Problemas clásicos de rutas y navegación
- Comunidad de desarrolladores de Python y Flask

---

## 📚 Referencias

- [BFS Algorithm - GeeksforGeeks](https://www.geeksforgeeks.org/breadth-first-search-or-bfs-for-a-graph/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Graph Theory Basics](https://en.wikipedia.org/wiki/Graph_theory)

---

## 📞 Soporte

Si tienes alguna pregunta o problema:

1. 🐛 **Reporta bugs** en [Issues](https://github.com/tu-usuario/bfs-municipios/issues)
2. 💡 **Solicita features** en [Issues](https://github.com/tu-usuario/bfs-municipios/issues)
3. 📧 **Contacto directo**: tu-email@ejemplo.com

---

<div align="center">

**Si este proyecto te fue útil, dale una ⭐**

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=tu-usuario.bfs-municipios)

---

**Hecho con ❤️ y ☕ en Colombia**

</div>
