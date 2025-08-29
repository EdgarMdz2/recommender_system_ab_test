# 📊 Prueba A/B de Sistema de Recomendaciones  

Este proyecto analiza los resultados de una prueba A/B (*recommender_system_test*) realizada para evaluar el impacto de un nuevo sistema de recomendaciones en el comportamiento de los usuarios de una tienda en línea. El test se enfocó en las tasas de conversión a lo largo del embudo:  

`product_page → product_cart → purchase`  

---

## 🎯 Descripción del Proyecto  

- **Objetivo:** Evaluar si el nuevo sistema de recomendaciones mejora la conversión en cada etapa del embudo de compras.  
- **Grupos de prueba:**  
  - **Grupo A (Control):** Proceso de compra actual.  
  - **Grupo B (Tratamiento):** Proceso de compra con el nuevo sistema de recomendaciones.  
- **Fechas:**  
  - Inicio: 2020-12-07  
  - Últimos usuarios admitidos: 2020-12-21  
  - Fin: 2021-01-01  
- **Audiencia:** 15% de los nuevos usuarios en la región de la UE.  
- **Resultado esperado:** Al menos **+10% de mejora** en cada etapa del embudo.  

---

## 📂 Descripción de los Datos  

- **`ab_project_marketing_events_us.csv`** – Calendario de campañas de marketing.  
- **`final_ab_new_users_upd_us.csv`** – Nuevos registros de usuarios.  
- **`final_ab_events_upd_us.csv`** – Eventos de los nuevos usuarios (ej. `product_page`, `product_cart`, `purchase`).  
- **`final_ab_participants_upd_us.csv`** – Participantes del test y grupo asignado.  

---

## 🔍 Metodología  

1. **Análisis Exploratorio de Datos (EDA)**  
   - Limpieza de datos: eliminación de registros irrelevantes (ej. usuarios en otras pruebas simultáneas).  
   - Construcción del embudo de eventos para ambos grupos.  

2. **Análisis del Embudo de Conversión**  
   - Comparación de métricas en cada etapa del flujo (`product_page → product_cart → purchase`).  

3. **Prueba Estadística**  
   - Evaluación de la significancia en las diferencias de conversión.  

---

## 📈 Principales Conclusiones  

- **No se encontró una mejora estadísticamente significativa** en las conversiones del Grupo B.  
- El **grupo de control (A)** fue casi **3 veces más grande** que el Grupo B, lo que pudo sesgar los resultados.  
- **Recomendación:** repetir la prueba con grupos balanceados para obtener conclusiones más confiables.  

---

## 🎨 Visualización y Presentación  

Los resultados se resumieron en una **presentación en PowerPoint**, con embudos visuales claros y explicaciones sencillas de la prueba estadística, lo que facilitó la comunicación de hallazgos a una audiencia no técnica.  

---

## 🛠️ Tecnologías Utilizadas  

- **Python** (pandas, numpy, scipy, matplotlib, seaborn)  
- **Jupyter Notebook**  
- **PowerPoint** para la presentación de resultados  

---

