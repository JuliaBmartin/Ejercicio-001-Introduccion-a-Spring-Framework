# Spring Framework: Introducción Práctica

Este proyecto es un ejercicio introductorio diseñado para comprender y aplicar los conceptos fundamentales de **Spring Framework**, centrándose específicamente en la **Inversión de Control (IoC)** y la **Inyección de Dependencias (DI)**.

## 📋 Resumen del Ejercicio

El proyecto demuestra las diferentes formas en las que Spring puede gestionar y "conectar" los componentes de una aplicación, facilitando el desacoplamiento y la mantenibilidad del código.

### Conceptos Clave Implementados:

1.  **Configuración mediante Anotaciones:**
    *   Uso de `@Service` y `@Controller` para el registro automático de componentes.
    *   Inyección de dependencias a través de constructor en `EmployeeController`.
2.  **Java Config (`@Configuration`):**
    *   Definición manual de beans en la clase `BeansConfig` usando la anotación `@Bean`.
3.  **Configuración Mixta:**
    *   Integración de archivos de configuración antiguos mediante `@ImportResource("classpath:beans.xml")`.
4.  **Gestión de Ambigüedad:**
    *   Implementación de múltiples servicios para una misma interfaz (`CustomerService`) y uso de `@Primary` para resolver conflictos de inyección.
5.  **Escaneo de Componentes:**
    *   Configuración personalizada de `@ComponentScan` en la clase principal para abarcar múltiples paquetes.

---

## 🚀 Descripción del Ejercicio

**Objetivo:** Comprender cómo Spring desacopla la creación de objetos de su uso, permitiendo que el framework gestione el ciclo de vida de los componentes.

### Estructura del Proyecto

*   **Interfaces:** Definen el contrato (ej. `EmployeeService`, `CustomerService`).
*   **Implementaciones:** Clases que contienen la lógica de negocio (ej. `EmployeeServiceImpl`, `CustomerAServiceImpl`).
*   **Controladores:** `EmployeeController` actúa como el punto de entrada, utilizando los servicios inyectados.
*   **Configuración:** `BeansConfig` centraliza la gestión de beans que requieren configuración especial.

### Flujo de Ejecución

1.  Al arrancar la aplicación (`App.java`), Spring escanea los paquetes configurados.
2.  Crea instancias de los servicios y controladores.
3.  Inyecta las dependencias necesarias en el controlador.
4.  Desde el `ApplicationContext`, se recupera el controlador y se ejecutan sus métodos para demostrar que todo está correctamente "cableado".

---

## 💡 Conclusiones

Este ejercicio permite visualizar la potencia de Spring para:
*   **Reducir el acoplamiento:** El controlador no necesita saber cómo instanciar sus servicios.
*   **Facilitar la escalabilidad:** Podemos añadir o intercambiar implementaciones con cambios mínimos en la configuración.
*   **Centralizar la gestión:** El contenedor de Spring tiene el control total sobre el ciclo de vida de los objetos.
