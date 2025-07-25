# 🏥 Sistema de Gestión de Citas Médicas - Hospital "Vida Sana"

Este proyecto corresponde al desarrollo de un sistema de base de datos para gestionar eficientemente la información médica del Hospital "Vida Sana". El sistema busca eliminar el uso de hojas de cálculo y resolver problemas como pérdida de datos, citas duplicadas y dificultades para acceder a historiales médicos.

## 📌 Objetivo del Proyecto

Implementar un sistema relacional que permita:
- Registrar y consultar información de pacientes.
- Registrar y gestionar información del personal médico.
- Agendar, cancelar y consultar citas médicas.
- Registrar diagnósticos médicos posteriores a la atención.

---

## 🧩 Modelo Entidad-Relación (DER)

El modelo DER define las relaciones entre las principales entidades del sistema:

- **PACIENTE**
- **MÉDICOS**
- **CITAS MÉDICAS**
- **DIAGNÓSTICO**

Relaciones:
- Un paciente puede tener muchas citas médicas (1:N).
- Un médico puede atender muchas citas médicas (1:N).
- Una cita médica puede tener un solo diagnóstico (1:1).

[Ver PDF del Proyecto](DiagramaEntidad-Relación(DER).drawio.pdf)

---

## 🧱 Modelo Relacional

[Ver PDF del Proyecto](ModeloRelacional..drawio.pdf)

---

## 🔄 Reglas de Negocio

- Un paciente puede tener múltiples citas, pero una cita pertenece a un solo paciente.
- Un médico puede atender múltiples citas, pero una cita es atendida por un solo médico.
- Una cita puede tener un solo diagnóstico, y cada diagnóstico está ligado a una sola cita.
- No se puede registrar un diagnóstico sin una cita completada.
- Las citas deben tener un estado: `pendiente`, `completada` o `cancelada`.

---

## 👨‍💻 Autor

- **Vanessa Gómez López**

---

## 📁 Archivos Adjuntos

- `Modelo Relacional.drawio.pdf` – Diagrama Relacional.
- `Modelo Entidad-Relación` – Diagrama DER.
