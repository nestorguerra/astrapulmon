# 🫁 NSCLC Clinical Guide

Una aplicación web móvil de apoyo al diagnóstico y manejo del Cáncer de Pulmón No Microcítico (NSCLC), basada en las guías NCCN v3.2023.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![NCCN](https://img.shields.io/badge/NCCN-v3.2023-orange)

## 📱 Demo

Accede a la aplicación en vivo: **[https://tu-usuario.github.io/nsclc-clinical-guide](https://tu-usuario.github.io/nsclc-clinical-guide)**

## ✨ Características

### 🔍 Evaluador de Nódulos Pulmonares
- Calculadora interactiva basada en las guías Fleischner Society 2017
- Evaluación por tipo de nódulo (sólido, ground glass, part-solid, múltiples)
- Estratificación por tamaño y perfil de riesgo
- Recomendaciones de seguimiento automáticas

### 📋 Calculadora de Estadificación TNM
- Sistema TNM 8ª Edición AJCC/UICC
- Cálculo automático del estadio clínico
- Información de supervivencia a 5 años
- Recomendaciones de workup por estadio

### 🧬 Panel de Biomarcadores
Información completa sobre todos los biomarcadores accionables:
- **EGFR** (mutaciones sensibilizantes, T790M, exón 20)
- **ALK** (reordenamientos)
- **ROS1** (fusiones)
- **KRAS G12C**
- **BRAF V600E**
- **MET exón 14 skipping**
- **RET** (fusiones)
- **NTRK 1/2/3** (fusiones)
- **HER2/ERBB2** (mutaciones)
- **PD-L1** (expresión)

### 💊 Algoritmos de Tratamiento
- Flowcharts interactivos por estadio (IA - IV)
- Terapia neoadyuvante y adyuvante
- Regímenes de quimio-inmunoterapia
- Indicaciones de radioterapia

## 🚀 Instalación

### Opción 1: GitHub Pages (Recomendado)

1. Haz fork de este repositorio
2. Ve a **Settings** → **Pages**
3. En "Source", selecciona **main** branch y carpeta **/ (root)**
4. Tu app estará disponible en `https://tu-usuario.github.io/nsclc-clinical-guide`

### Opción 2: Local

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/nsclc-clinical-guide.git

# Entrar al directorio
cd nsclc-clinical-guide

# Abrir en el navegador
open index.html
# o simplemente arrastra el archivo al navegador
```

### Opción 3: Servidor local

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js
npx serve
```

## 📁 Estructura del Proyecto

```
nsclc-clinical-guide/
├── index.html          # Aplicación principal (standalone)
├── README.md           # Documentación
├── LICENSE             # Licencia MIT
├── .gitignore          # Archivos ignorados por Git
├── .nojekyll           # Deshabilita Jekyll en GitHub Pages
└── assets/
    └── screenshots/    # Capturas de pantalla (opcional)
```

## 🛠️ Tecnologías

- **HTML5** - Estructura
- **CSS3** - Estilos (variables CSS, flexbox, grid)
- **JavaScript** - Lógica de la aplicación
- **Google Fonts** - Tipografía (Inter, JetBrains Mono)

Sin dependencias externas. Todo en un solo archivo HTML para máxima portabilidad.

## 📖 Uso Clínico

### Evaluación de Nódulos
1. Navega a la sección "Nódulo"
2. Selecciona el tipo de nódulo
3. Indica el tamaño
4. Selecciona el perfil de riesgo del paciente
5. Obtén la recomendación de seguimiento

### Estadificación
1. Navega a la sección "Estadio"
2. Selecciona T, N y M
3. Obtén el estadio calculado con recomendaciones

### Biomarcadores
1. Navega a la sección "Biomarkers"
2. Toca en cada biomarcador para ver las terapias disponibles

## ⚠️ Disclaimer

> **Esta herramienta es únicamente de apoyo clínico.**
> 
> Las decisiones diagnósticas y terapéuticas deben ser tomadas por profesionales médicos en el contexto de una evaluación multidisciplinar, considerando las características individuales de cada paciente.
> 
> Esta aplicación no sustituye el juicio clínico ni las guías oficiales actualizadas.

## 📚 Referencias

- [NCCN Guidelines for Non-Small Cell Lung Cancer v3.2023](https://www.nccn.org/guidelines/guidelines-detail?category=1&id=1450)
- [Fleischner Society Guidelines 2017](https://pubs.rsna.org/doi/10.1148/radiol.2017161659)
- [AJCC Cancer Staging Manual, 8th Edition](https://www.springer.com/gp/book/9783319406176)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Haz fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Añadir nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

## 👨‍⚕️ Autor

Desarrollado como herramienta de apoyo clínico para profesionales de oncología.

---

<p align="center">
  <strong>🩺 Para uso profesional médico únicamente</strong>
</p>
