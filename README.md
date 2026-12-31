<div align="center">

# GA-TL-04

**Taller: esquema de fragmentación y replicación de BDD**

![UTEQ](https://img.shields.io/badge/UTEQ-Ingenier%C3%ADa%20de%20Software-1f6feb?style=flat-square)
![Asignatura](https://img.shields.io/badge/Aplicaciones%20Distribuidas-ISR--701-8957e5?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-pdflatex%20%2B%20biber-008080?style=flat-square&logo=latex&logoColor=white)

</div>

---

Séptimo nivel, paralelo A · SPA 2026-2027 · Actividad formativa grupal que prepara GA-PE-U3 y TA-IND-03. Diseña cómo se reparten y replican las tablas `rtv_turnos` y `rtv_inspeccion` del sistema de Revisión Técnica Vehicular (RTV) en tres nodos.

**Integrantes**

- Kevin Leonel García Bazurto
- Bryan Humberto Lombeida Escaleras
- Carlos Alexander Manotoa Alava
- Eduardo David Reinoso Vélez

Docente: Gleiston Cicerón Guerrero Ulloa, PhD

Cierre: sábado 2 de enero de 2027, 23:59

Repositorio: https://github.com/BryanLomb/GA-TL-04-FORM

## Proyecto base

El taller se apoya en el PFC del RTV, desarrollado por el equipo de Kevin García:

- [AppWebRevisionVehicular](https://github.com/NixonPiguave/AppWebRevisionVehicular): aplicación de origen, con las tablas `rtv_turnos` y `rtv_inspeccion`.
- [TA-PFC-E2](https://github.com/NixonPiguave/TA-PFC-E2): entrega 2 del PFC, con PostgreSQL 17 y el análisis CAP/PACELC que prioriza la consistencia.

## Estructura

```
GA-TL-04-FORM/
├── docs/tl04/
│   ├── main.tex          # Archivo principal del documento
│   ├── referencias.bib   # Referencias en formato IEEE (biblatex)
│   ├── secciones/        # Una sección por archivo, del 01 al 07
│   └── figuras/          # Diagrama de distribución (.drawio y .pdf)
├── REPARTO_GA-TL-04.md   # Distribución del trabajo
├── .gitignore
└── README.md
```

## Compilación

Requisitos: MiKTeX o TeX Live con `pdflatex` y `biber`.

Clonar el repositorio y entrar a la carpeta del documento:

```
git clone https://github.com/BryanLomb/GA-TL-04-FORM.git
cd GA-TL-04-FORM/docs/tl04
```

Ejecutar en este orden:

```
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El resultado es `docs/tl04/main.pdf`. Paquetes que carga `main.tex`: `inputenc`, `fontenc`, `babel` (spanish), `geometry`, `graphicx`, `booktabs`, `array`, `hyperref` y `biblatex` (backend `biber`, estilo `ieee`). MiKTeX los instala al compilar; en TeX Live deben estar instalados.
