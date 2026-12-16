# Lavandería Espuma Clara

Aplicación de escritorio (JavaFX) para registrar los pedidos de una lavandería de barrio: ropa, edredones y calzado.
Proyecto de la Evaluación Final Transversal de DSY1102 Programación Orientada a Objetos.

Integrantes: Alonso Herrera y Vicente Muñoz

Variante sorteada: Regla R2 (máximo 5 pedidos por cliente) e Interfaz I2 (estado visible en la tabla).

## Cómo ejecutarlo

1. Tener MySQL encendido y correr el script `bd/espuma_clara.sql` (crea la base `espuma_clara`, las tablas y unos datos de prueba).
2. Revisar usuario y clave en `src/main/java/com/espumaclara/dao/ConexionBD.java`.
3. Abrir el proyecto en IntelliJ como proyecto Maven y ejecutar `MainApp`
   (o desde la consola: `mvn javafx:run`).

Necesita JDK 17 o superior.

## Estructura

- `modelo`: Pedido (abstracta), PedidoRopa, PedidoEdredon, PedidoCalzado, Cliente, la interfaz Higienizable y los enum de listas cerradas.
- `excepciones`: DatoInvalidoException, LimiteExcedidoException y DAOException.
- `dao`: interfaces PedidoDAO y ClienteDAO, sus implementaciones para MySQL y la clase ConexionBD.
- `repositorio`: PedidoRepository y ClienteRepository (aquí vive la regla R2).
- `controlador`: controladores de las tres vistas.
- `resources/vista`: archivos FXML. `resources/estilos`: hoja de estilos.
- `bd`: script SQL. `docs`: modelo entidad-relación.
