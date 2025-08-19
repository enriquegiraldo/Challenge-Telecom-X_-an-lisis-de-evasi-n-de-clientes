---

# 📊 Challenge Telecom X: Análisis de Evasión de Clientes

Este proyecto es un análisis exploratorio y visual del fenómeno de **churn (evasión de clientes)**. Utilizando un dataset de la empresa ficticia de telecomunicaciones **Telecom X**, el objetivo es identificar qué factores influyen en la cancelación de servicios por parte de los clientes y proponer estrategias de retención efectivas.

El análisis se realizó en Python, usando librerías esenciales para la ciencia de datos como `pandas`, `matplotlib` y `seaborn`.

---

## 📁 Contenido del Proyecto

- **Exploración General:** Revisión inicial de los datos.
- **Limpieza y Transformación:** Preparación de las variables para el análisis.
- **Análisis de Correlaciones:** Descubrimiento de relaciones entre la variable `churn` y otras variables del dataset.
- **Visualización de Patrones:** Creación de gráficos para una comprensión intuitiva de los hallazgos.
- **Generación de Nuevas Variables:** Creación de la variable `total_services` para sumar el número de servicios contratados por cada cliente.
- **Interpretación de Resultados:** Extracción de conclusiones clave y propuesta de estrategias de retención.

---

## 🧰 Tecnologías y Librerías Utilizadas

- **Python 3**
- **Pandas:** Para manipulación y análisis de datos.
- **NumPy:** Para operaciones numéricas.
- **Matplotlib:** Para visualización básica.
- **Seaborn:** Para visualizaciones estadísticas avanzadas.
- **Google Colab:** Como entorno de desarrollo.

---

## 📈 Hallazgos Clave

El análisis reveló que los siguientes factores están fuertemente asociados con una mayor probabilidad de que un cliente se dé de baja:

* **Antigüedad del Cliente (`customer_tenure`):** Los clientes más recientes son significativamente más propensos a la evasión.
* **Cargos Mensuales Elevados (`account_charges_monthly`):** Existe una correlación positiva con la cancelación del servicio.
* **Contrato Mensual (`account_contract`):** Los clientes con este tipo de contrato tienen la tasa de evasión más alta.
* **Pocos Servicios Contratados (`total_services`):** Los clientes que contratan menos servicios son más propensos a irse.

---

## 🧠 Propuesta de Estrategia

Basado en los hallazgos, se recomiendan las siguientes acciones para reducir la tasa de evasión:

1.  **Fidelización Temprana:** Implementar programas de **`onboarding` y seguimiento** durante los primeros meses para garantizar la satisfacción de los nuevos clientes.
2.  **Ofertas Personalizadas:** Ofrecer **descuentos o beneficios especiales** a clientes con facturas mensuales altas para aliviar la percepción de costos elevados.
3.  **Incentivar Contratos a Largo Plazo:** Promover los contratos de un año o más mediante **descuentos o ventajas exclusivas**.
4.  **Promoción de Paquetes (`Bundles`):** Incentivar la contratación de múltiples servicios, ya que los clientes con más servicios tienden a ser más fieles.

---

## 🧑 Autor

**Enrique Giraldo Puentes** *Estudiante de Análisis y Desarrollo de Software – SENA* *Contacto:* enriquegiraldo@hotmail.es
*LinkedIn:* [Enrique Giraldo Puentes](https://www.linkedin.com/in/enrique-giraldo-puentes-cc80123548?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3Bmzi9NupwRjmLVv7jg%2BxaNg%3D%3D)

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia [MIT](https://opensource.org/licenses/MIT). Eres libre de usarlo, modificarlo y compartirlo para fines educativos o profesionales.