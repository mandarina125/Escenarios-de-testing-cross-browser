# Escenarios-de-testing-cross-browser
# Cross-browser testing (TechSoft) - Proyecto listo

Este proyecto contiene una prueba automatizada sencilla (Selenium + TestNG + WebDriverManager) que abre `https://example.com` en **Chrome** y **Firefox** en modo *headless*, verifica el título de la página y cierra el navegador.

## Estructura del proyecto
- `pom.xml` - dependencias y configuración de Maven.
- `testng.xml` - suite TestNG que ejecuta la misma prueba en Chrome y Firefox.
- `src/test/java/com/techsoft/tests/CrossBrowserTest.java` - clase de prueba.
- `report.md` - análisis de ventajas/limitaciones del testing cross-browser.
- `reflection.md` - reflexión sobre la experiencia.

## Requisitos (mínimos)
1. JDK 11 o superior.
2. Maven 3.6+.
3. Conexión a Internet (para descargar dependencias y drivers la primera vez).
4. Navegadores (Chrome y Firefox) instalados si quieres ejecutar en modo *headed* o para compatibilidad local.

## Cómo ejecutar (desde la terminal en el directorio del proyecto)
```bash
# compilar y ejecutar la suite TestNG definida en testng.xml
mvn test
```

> El proyecto está configurado para que `mvn test` ejecute la suite `testng.xml` vía el plugin Surefire.

## Ejecutar en modo no-headless (debug / ver qué pasa en pantalla)
Edita `CrossBrowserTest.java` y sustituye `options.setHeadless(true);` por `options.setHeadless(false);` o quita esa línea, luego ejecuta `mvn test` nuevamente. Ten en cuenta que ejecutar en modo headed abrirá ventanas reales en el equipo que ejecute las pruebas.

## Dependencias clave (versiones usadas)
- Selenium Java 4.34.0. citeturn0search16
- WebDriverManager 6.2.0. citeturn0search13
- TestNG 7.11.0. citeturn1search1
