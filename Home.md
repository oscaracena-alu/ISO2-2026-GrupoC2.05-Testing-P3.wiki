# 🌿 Wiki del Proyecto: ISO2-2026-GrupoC2.05-Testing-P3

Bienvenido a la wiki del repositorio correspondiente al **Problema 3: Sistema de Recomendaciones de Riego en Invernaderos** de la asignatura **Ingeniería del Software II** (Curso 2026/2027) — Grupo C2.05.

---

## 🔗 Enlaces Generales
* **Repositorio Central del Grupo:** [ISO26-ISO2-3C2.05](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05)
* **Hub Central en la Wiki Principal:** [Parte Testing en Wiki Principal](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/wiki/Parte-Testing)
* **Código Fuente (GitHub):** [ISO2-2026-GrupoC2.05-Testing-P3](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P3)

---

## 👥 Responsables y Distribución de Roles

Conforme al modelo de rotación colaborativa entre problemas:

| Paso | Descripción | Rama Git / Fichero | Responsables |
| :--- | :--- | :--- | :--- |
| **Paso 1** | ✅ Implementación del programa en Maven (lógica de dominio y CLI) | Rama `develop` | **Sub-equipo 3:** Pedro Molero Arenas (`@pedro-molero`), Rubén León Castellanos (`@Ruben179`) y Javier Prieto Jaime (`@JaviP19`) |
| **Paso 2** | ✅ Diseño formal de casos de prueba teóricos | `documents/ISO2-2026-GrupoC2.05-Testing-P3.pdf` | **Sub-equipo 1:** Óscar Aceña Herrera (`@oscaracena-alu`) y Rodrigo Juanes Díaz-Carralero (`@Rodrigo-Juanes`) |
| **Paso 3** | ✅ Implementación de tests unitarios (JUnit) y cobertura | Rama `hotfix` | **Sub-equipo 2:** Gabriel Martín García-Aranda (`@GabrielM67`) y Miguel Ángel León Mata (`@Miguel-Angel-14`) |

> **Leyenda de estado:** ✅ Completado | 🟡 En progreso | ⏳ Pendiente

---

## 📄 Paso 2: Memoria Técnica de Casos de Prueba (Ejercicio Teórico)

* **Documento PDF oficial de entrega:** [`ISO2-2026-GrupoC2.05-Testing-P3.pdf`](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P3/blob/develop/documents/ISO2-2026-GrupoC2.05-Testing-P3.pdf)
* **Fuentes LaTeX:** Disponibles en la carpeta [`documents/`](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P3/tree/develop/documents).
* **Resumen de técnicas aplicadas:**
  * Particiones de equivalencia y análisis de valores límite (AVL).
  * Conjetura de errores (CE).
  * Análisis combinatorio y cobertura *Each-Use*.
  * Cobertura *Pairwise* (verificada mediante PICT).
  * Cobertura de decisiones y cobertura MC/DC.

---

## 🧪 Paso 3: Informe de Pruebas Unitarias y Cobertura (Prácticas de Laboratorio)

* **Rama de trabajo:** `hotfix`
* **Herramientas de testing:** JUnit 5 (Jupiter), Maven Surefire, JaCoCo.
* **Umbral exigido:** Cobertura $\ge 80\%$ en métodos críticos de negocio.

### Resumen de Ejecución de Pruebas (Surefire)
* **Total de pruebas ejecutadas:** 357 (`RecomendadorRiegoTest`)
* **Pruebas superadas:** 357
* **Fallos / Errores / Omitidas:** 0

### Resultados de Cobertura de Código (JaCoCo)

| Paquete / Clase | % Instrucciones | % Ramas | % Líneas | % Métodos | Estado |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `domain` (`RecomendadorRiego`, `PrevisionLluvia`, `Riego`) | 100% (188/188) | 100% (50/50) | 100% (36/36) | 100% (5/5) | ✅ |
| `exceptions` (`DatosEntradaInvalidoException`) | 100% (4/4) | — (0/0) | 100% (2/2) | 100% (1/1) | ✅ |
| `ui` (`Main`, CLI fuera de alcance unitario) | 0% (0/104) | 0% (0/2) | 0% (0/25) | 0% (0/2) | — |
| **Total Lógica de Negocio (`domain` + `exceptions`)** | **100% (192/192)** | **100% (50/50)** | **100% (38/38)** | **100% (6/6)** | ✅ |
| **Total Proyecto (incluyendo `ui`)** | **64,9% (192/296)** | **96,2% (50/52)** | **60,3% (38/63)** | **75,0% (6/8)** | ✅ ($\ge 80\%$ en lógica de negocio) |

---

## 🤖 Uso de Inteligencia Artificial

* **Herramientas y modelos:** **Antigravity (Gemini 4 Hydrogen)** (Sub-equipo 1), **Claude** y **ChatGPT** (Sub-equipos 2 y 3). Servicios en la nube, sin cuantización local.
* **Forma de trabajo (*Man-in-the-Loop*):** Validación previa antes de generar código o documentación, contraste con la implementación real, generación asistida y validación final de los 357 tests y cobertura.
* **Aplicación por fase:**
  * **Paso 1 (Implementación Maven):** Asistencia en lógica de recomendación de riego, excepciones y CLI (Claude / ChatGPT).
  * **Paso 2 (Diseño teórico y LaTeX):** Asistencia en análisis de decisiones, MC/DC, modelo PICT y redacción en LaTeX (Antigravity / Gemini 4 Hydrogen).
  * **Paso 3 (JUnit y JaCoCo):** Apoyo en automatización de los 357 tests JUnit 5 y verificación de cobertura JaCoCo al 100 % en lógica de negocio (Claude / ChatGPT).
