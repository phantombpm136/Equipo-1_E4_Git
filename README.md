# Equipo 2 — Evidencia 5: Pipeline Integrado

**Integrantes del equipo:**
* Alberto Daniel Islas Chavarín
* Guadalupe Noemí Hernández Mares

**Repositorio oficial:** https://github.com  
**Fecha de entrega:** 20 de diciembre de 2026  
🔗 **Enlace al trabajo final (Google Sheets):** [Ver documento en Drive](https://google.com)

---

## 📋 Descripción

Pipeline ETL integrado para procesar ventas de una tienda. Toma datos crudos generados de forma sintética, los limpia, los transforma y genera un reporte final agregado.

---

## 🚀 Instrucciones para ejecutar el pipeline completo

Para replicar y ejecutar todo el flujo de datos de principio a fin, sigue estos pasos en tu terminal o en Google Colab:

### 1. Clonar el repositorio
```bash
git clone https://github.com
cd Equipo-1_E4_Git
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Ejecutar las etapas del pipeline
Corre los scripts de la carpeta `src/` en el siguiente orden:

1. **Generación de datos crudos (`raw`):**
   ```bash
   python src/generar_datos.py
   ```
2. **Ingesta, limpieza, transformación y agregación (`gold`):**
   ```bash
   python src/pipeline.py
   ```

---

## 📊 Reporte de tiempo y tamaño de los datos por etapa

Métricas reales obtenidas al ejecutar el pipeline completo:

| Etapa del Pipeline | Script / Archivo de salida | Tiempo de ejecución | Tamaño del archivo | Registros (Filas) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Generación de datos crudos** | `src/generar_datos.py` → `data/raw/ventas.csv` | 0.731 s | 23 KB | 1,000 filas |
| **2. Limpieza, transformación y agregación** | `src/pipeline.py` → `data/gold/reporte_final.csv` | 0.748 s | 190 Bytes | 12 filas |
| **Total del Pipeline** | Ejecución completa | **1.479 s** | — | — |
