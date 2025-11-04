# TrainingPath

**Repositorio** que recopila todas las prácticas, documentación y entregables desarrollados durante el *Application Security Training Path*.
Incluye teoría, ejercicios prácticos, entregables formales (PPT/Word) y entornos técnicos (Docker, GitLab CI/CD, SAST/SCA/Container Security).

---

## Descripción general

Este repositorio está organizado para reflejar la progresión completa del itinerario de formación en *Application Security* (AppSec), abarcando desde los fundamentos teóricos de seguridad en aplicaciones hasta la implementación de pipelines CI/CD seguras integrando controles automáticos de seguridad.

Cada semana del programa incluye:

* **Conceptos teóricos** clave documentados en Markdown
* **Ejercicios prácticos** con entregables reales (Word/PPT, código, configuraciones, etc.)
* **Buenas prácticas corporativas** aplicadas a documentación y presentación
* **Integraciones técnicas**: Docker, GitLab, DevSecOps, análisis estático/dinámico y escaneo de dependencias

---

## Estructura del repositorio

```text
AppSec-Training-Path/
├─ README.md                        # Este archivo: resumen técnico general
├─ DockerGitlab/
│  ├─ README.md
│  ├─ documentacion/
│  │  ├─ Gitlab.md
│  │  ├─ Pipeline.md
│  ├─ docker-compose.yml
│  ├─ .gitlab-ci.yml
├─ DefaultDojo/
│  ├─ dojo.py
```

---

## 🧠 Contenidos y aprendizajes clave

| Semana | Enfoque principal                   | Entregables / Resultados                                                                                     |
| :----- | :---------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **1**  | Fundamentos de Application Security | Teoría OWASP, CIA Triad, defectos, CWE/CVE. Correo profesional sobre OWASP Top 10.                           |
| **2**  | Seguridad en SDLC y Cloud           | Informe SAST/DAST/SCA, presentación SaaS/IaaS/PaaS, identidad y DevSecOps.                                   |
| **3**  | CI/CD Seguro con GitLab             | Instalación segura de GitLab CE, pipeline PetClinic con SAST, SCA, Docker Scan, logging y variables seguras. |

---

##  Stack y herramientas utilizadas

| Área                               | Herramientas / Tecnologías                                                  |
| ---------------------------------- | --------------------------------------------------------------------------- |
| **Infraestructura y contenedores** | Docker, Docker Compose                                                      |
| **Versionado y CI/CD**             | GitLab CE, GitLab Runner                                                    |
| **Análisis de seguridad**          | SonarQube, OWASP Dependency Check, Trivy                                    |
| **Lenguajes / Frameworks**         | Java, Maven (Spring PetClinic), YAML                                        |
| **Documentación**                  | Markdown, MS Word, PowerPoint                                               |
| **Automatización y logs**          | GitLab CI/CD pipelines con stages: *build*, *test*, *sast*, *sca*, *deploy* |

---

##  Arquitectura de CI/CD implementada

```text
              ┌────────────────────┐
              │ Developer commits  │
              └────────┬───────────┘
                       │
                ┌──────▼──────┐
                │ GitLab CI   │
                └──────┬──────┘
          ┌────────────┼────────────┐
          │             │            │
   ┌──────▼─────┐ ┌─────▼──────┐ ┌───▼────────┐
   │ Build/Test │ │ SAST/SCA   │ │ Deploy/CD  │
   └────────────┘ └────────────┘ └────────────┘
          │             │
          ▼             ▼
   Artefacts       Reports (.csv, .json)
```

**Características de seguridad:**

* Variables sensibles gestionadas en *GitLab CI Variables* (mask + protected).
* Escaneo de código fuente (SAST), dependencias (SCA) e imágenes Docker.
* Control de flujo *Delivery/Deployment* con `when: manual`.
* Revisión automatizada de vulnerabilidades críticas.

---

## Buenas prácticas de seguridad aplicadas

* Uso de *network isolation* y *privileged runners* limitados.
* Persistencia de datos mediante volúmenes y certificados TLS propios.
* MFA habilitado para administradores.
* *Least Privilege Access* aplicado a usuarios y tokens de GitLab.
* Políticas de escaneo continuo integradas en pipeline.
* Versionado y revisión técnica (PR template + commits convencionales).

---

## Cómo reproducir el entorno GitLab

```bash
# Clonar el repositorio
git clone https://github.com/isabel-jmontalban/AppSec-Training-Path.git
cd AppSec-Training-Path/docs/practicas/04_gitlab_pipeline

# Iniciar GitLab en Docker
docker-compose up -d

>  Nota: limitar recursos de CPU/RAM en `docker-compose.yml` según el host.

---


##  Autor
**Isabel Juárez Montalbán**

Este repositorio es de uso académico y formativo.
