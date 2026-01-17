# ✅ Validación de Formulario en Java (Swing)

Este proyecto tiene como **objetivo principal** demostrar la **implementación de validaciones básicas en formularios Java**, utilizando **ventanas gráficas (Swing)** y **eventos**, aplicando buenas prácticas en la interacción con el usuario.

La aplicación fue desarrollada con **Java SE** y el **editor visual de NetBeans**, permitiendo validar la entrada de datos en tiempo real dentro de un formulario gráfico.

Este proyecto es ideal para:
- Prácticas académicas
- Proyectos escolares
- Aprendizaje de Swing
- Base para sistemas más complejos

📌 **Nota importante:**  
El archivo `.form` es generado automáticamente por NetBeans y contiene la estructura visual del formulario.  
**No se recomienda modificarlo manualmente**, ya que puede causar errores en el diseño.

✨ Proyecto desarrollado en **Java con Swing**

---

## 🖥️ Descripción general

La aplicación muestra una ventana (`JFrame`) que contiene un formulario con distintos campos de texto y un botón de validación.  
Cada campo cuenta con reglas específicas para asegurar que el usuario ingrese únicamente el tipo de dato correcto.

El diseño de la interfaz está contenido dentro de un `JPanel` y utiliza **GroupLayout**, generado automáticamente por NetBeans.

---

## 📋 Campos del formulario y validaciones

### 🔢 Campo Número
- Acepta únicamente valores numéricos.
- Validación mediante el evento `keyTyped`.
- Bloquea letras y caracteres especiales.

### 👤 Campo Nombre
- Permite solo letras.
- Evita números y símbolos.
- Ideal para nombres de personas.

### ☎️ Campo Teléfono
- Acepta únicamente números.
- Preparado para validar longitud telefónica.
- Controlado con eventos del teclado.

### 🆔 Campo CURP
- Campo de texto para ingresar la CURP.
- Permite letras y números.
- Preparado para validaciones más específicas.

---

## 🔘 Botón "Validar"

- Ejecuta un evento `actionPerformed`.
- Comprueba que los campos cumplan con las validaciones establecidas.
- Puede mostrar mensajes de confirmación o error.

---

## ⚙️ Funcionalidades técnicas

- Validación en tiempo real con `KeyListener`.
- Uso de `ActionListener` para acciones del botón.
- Componentes utilizados:
    - `JFrame`
    - `JPanel`
    - `JLabel`
    - `JTextField`
    - `JButton`
- Diseño automático con **GroupLayout**.
- Archivos `.java` y `.form` generados por NetBeans.

---

## 🧰 Tecnologías utilizadas

- Java SE
- Swing
- NetBeans IDE
- GroupLayout

---

## 📁 Estructura del proyecto

/src

└── formulario

├── Formulario.java

└── Formulario.form


---

## 🎯 Objetivo del proyecto

El objetivo principal es demostrar la **implementación de validaciones básicas en formularios Java**, utilizando ventanas gráficas y eventos, aplicando buenas prácticas en la interacción con el usuario.

Este proyecto es ideal para:
- Prácticas académicas
- Proyectos escolares
- Aprendizaje de Swing
- Base para sistemas más complejos

---

## 📌 Nota importante

El archivo `.form` es generado automáticamente por NetBeans y contiene la estructura visual del formulario.  
**No se recomienda modificarlo manualmente**, ya que puede causar errores en el diseño.

---

✨ Proyecto desarrollado en **Java con Swing**
