# Café-Andino-S.A.S.---Berrio---Tangarife
Maestria en Seguridad de la Información - Actividad 2 - Ciso Assistant en Café Andino S.A.S.

# Implementación de SGSI (ISO/IEC 27001:2022) y Auditoría GRC en CISO Assistant: Caso Café Andino S.A.S.

![ISO/IEC 27001:2022](https://img.shields.io/badge/Estándar-ISO%2FIEC%2027001%3A2022-005A9C?style=flat-square)
![NIST CSF 2.0](https://img.shields.io/badge/Marco-NIST%20CSF%202.0-2B5B84?style=flat-square)
![CISO Assistant](https://img.shields.io/badge/GRC-CISO%20Assistant%20CE-2EA44F?style=flat-square)
![Plataforma](https://img.shields.io/badge/Entorno-Kali%20Linux%20%7C%20Docker-557C94?style=flat-square)

---

## 📋 Resumen Ejecutivo y Propósito del Proyecto

Este repositorio documenta el diseño, despliegue, modelación operativa y evaluación de auditoría de un **Sistema de Gestión de Seguridad de la Información (SGSI)** para la organización caso de estudio **Café Andino S.A.S.**, utilizando la plataforma de Gobierno, Riesgo y Cumplimiento (GRC) de código abierto **CISO Assistant Community Edition**.

Desde una **perspectiva gerencial**, el proyecto demuestra cómo una pyme agroindustrial y de comercio electrónico puede estructurar su gobierno de ciberseguridad, proteger sus activos críticos, gestionar riesgos operativos y climáticos, y rendir cuentas ante la Junta Directiva mediante indicadores claros y decisiones basadas en el apetito de riesgo.

Desde una **perspectiva técnica**, el trabajo abarca el despliegue autoalojado sobre contenedores Docker en **Kali Linux** virtualizado, la parametrización relacional del ecosistema organizacional, la valoración cuantitativa/cualitativa de riesgos, el mapeo de controles del Anexo A de **ISO/IEC 27001:2022**, la evaluación de la función **GOBERNAR (GV)** del **NIST CSF 2.0** y la generación de la Declaración de Aplicabilidad (SoA).

---

## 🏛️ Arquitectura del Entorno Técnico

La instancia GRC fue desplegada en un entorno controlado con las siguientes especificaciones base:

* **Hipervisor:** Oracle VirtualBox (Red en modo *NAT* con redirección de puertos).
* **Sistema Operativo Anfitrión (VM):** Kali Linux (4 vCPU, 8GB RAM, 40GB de almacenamiento dinámico).
* **Motor de Contenedores:** Docker Engine + Docker Compose v2.
* **Plataforma GRC:** CISO Assistant Community Edition (orquestando servicios de *Frontend*, *Backend* y proxy inverso *Caddy* sobre `https://localhost:8443/`).
* **Dominio Principal Modelado:** `Café Andino S.A.S. - Berrio - Tangarife`

### Despliegue Rápido (Reproducibilidad)

```bash
# 1. Clonar el repositorio oficial de CISO Assistant CE
git clone --single-branch -b main [https://github.com/intuitem/ciso-assistant-community.git](https://github.com/intuitem/ciso-assistant-community.git)
cd ciso-assistant-community

# 2. Ejecutar el script de inicialización y creación de superusuario
./docker-compose.sh

# 3. Acceso a la interfaz web
# Navegar a https://localhost:8443/
```

* **La demostración en vivo de la instancia de CISO Assistant, el recorrido por las seis fases modeladas y la sustentación ejecutiva se encuentran disponibles en el siguiente enlace: Video de sustentación (10–12min): [Enlace al video en YouTube(https://youtu.be/gu_R_3jSx4Q)]**

## 👤 Autoría y Contribución

Este proyecto fue desarrollado de manera individual, asumiendo tanto el liderazgo técnico de implementación como la revisión de calidad, coherencia normativa y auditoría interna en todas las fases: 
**Integrante Correo Institucional, rol y Alcance de Contribución:** [Junior Armando Berrio Tangarife] - Liderazgo y Revisión Integral (Fases 1 a 6): Despliegue de infraestructura en Kali Linux/Docker, modelación parcial de Café Andino S.A.S., evaluación de riesgos, auditoría ISO 27001 / NIST CSF 2.0, redacción del informe IEEE y sustentación en video.
