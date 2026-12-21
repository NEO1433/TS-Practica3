<div align="center">

# Un curso para captarlos a todos

### *Modelado mediante dinámica de sistemas de un esquema piramidal disfrazado de curso de inversión*

<br>

**Práctica 3 · Teoría de Sistemas**

Grado en Ciencia, Gestión e Ingeniería de Servicios

Universidad Rey Juan Carlos · Curso 2026-2027

<br>

**Rodrigo Nuevo**

<br>

![URJC](https://img.shields.io/badge/URJC-CGIS-B30033?style=for-the-badge)
![Vensim](https://img.shields.io/badge/Vensim-PLE-1F6FEB?style=for-the-badge)
![Curso](https://img.shields.io/badge/Curso-2026--2027-555555?style=for-the-badge)
![Estado](https://img.shields.io/badge/Estado-Entregado-2EA043?style=for-the-badge)

**[📄 Leer la memoria completa](memoria/TS.Practica3.Rodrigo.Nuevo.pdf)**

</div>

---

## Sobre el proyecto

¿Puede un curso de inversión pagar la rentabilidad que promete? El modelo enfrenta esa promesa
con el interés compuesto real y simula la evolución de captados, inversores, caja y patrimonio
del gurú para determinar si el sistema es sostenible o si está destinado a un colapso
del que solo se beneficia quien lo dirige.

El caso analizado es un curso ficticio, "*La Comunidad Financiera*", que cobra 997 €, invita a invertir
3.000 € en el "*Fondo Único*" con una rentabilidad prometida del 2 % mensual y paga 300 € por cada
nuevo alumno captado.

## Resultados principales

<div align="center">

![Caja del esquema y patrimonio del gurú](simulaciones/Figura_04_caja_y_guru_base.png)

</div>

- **El esquema colapsa en el mes 52.** La caja llega a 141,3 M€ en el mes 30 y se agota cuando deja de entrar dinero nuevo.
- **57.393 inversores quedan atrapados**, con 172,2 M€ de capital que no se recupera.
- **El gurú acumula 129,5 M€**, que conserva intactos tras el colapso.
- **Prometer una rentabilidad realista no basta:** el sistema sigue colapsando en el mes 87 por la extracción del gurú y las comisiones.
- **El tamaño del mercado no cambia el momento del colapso**, solo la escala del daño.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| [`memoria/`](memoria/) | Memoria del trabajo en PDF |
| [`modelo/`](modelo/) | Modelo de dinámica de sistemas en Vensim (`.mdl`) y diagramas de sinergia y de Forrester |
| [`simulaciones/`](simulaciones/) | Gráficas de los escenarios simulados |

## Cómo abrir el modelo

1. Descargar e instalar **Vensim PLE** (gratuito para uso educativo).
2. Descargar el archivo `.mdl` de la carpeta [`modelo/`](modelo/).
3. Abrirlo desde **File → Open Model** y pulsar **Simulate** para ejecutar la simulación.
