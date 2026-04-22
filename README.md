# 🧪 Git Lab — Advanced Practice Repository

Este repositorio ha sido diseñado como un laboratorio práctico para desarrollar un dominio avanzado de Git, enfocado en comprender su funcionamiento interno y en resolver situaciones reales que ocurren en entornos profesionales.

---

## 🎯 Objetivo

El objetivo de este laboratorio es que el usuario:

- Comprenda el modelo interno de Git (snapshots vs cambios)
- Domine el flujo entre **working directory**, **staging area** y **repository**
- Sea capaz de resolver errores comunes y escenarios complejos
- Manipule el historial de manera segura y consciente
- Adquiera criterios sólidos para trabajar en equipo con Git

---

## 🧠 Enfoque de aprendizaje

Este laboratorio sigue un enfoque práctico y progresivo:

- Aprendizaje basado en ejercicios reales
- Resolución de problemas intencionalmente complejos
- Análisis del comportamiento de Git en cada operación
- Desarrollo de criterio técnico, no solo uso de comandos

---

## 🧱 Estructura del contenido

### 1. Fundamentos
- Modelo de snapshots
- Estados de archivos
- Uso del staging area

### 2. Gestión de cambios
- `git restore`
- `git reset` (`--soft`, `--mixed`, `--hard`)
- Control de estados y recuperación básica

### 3. Trabajo con ramas
- Creación y gestión de branches
- Estrategias de trabajo
- Manejo de divergencias

### 4. Resolución de conflictos
- Identificación de conflictos
- Resolución manual
- Buenas prácticas

### 5. Reescritura de historial
- `git rebase`
- `git rebase -i`
- Consideraciones y riesgos

### 6. Diagnóstico y recuperación
- `git reflog`
- Recuperación de commits
- Análisis de errores

---

## 🛠️ Configuración inicial

```bash
git init
git config user.name "Tu Nombre"
git config user.email "tu@email.com"
