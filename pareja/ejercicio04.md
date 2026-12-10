# Ejercicio 4: Videojuegos

## Clases
- Abstracta: Videojuego
- Interfaz: Descargable
- Concretas: VideojuegoDigital, VideojuegoFisico, Usuario, Pedido, LineaPedido, ListaFavoritos

## Relaciones
- VideojuegoDigital y VideojuegoFisico heredan de Videojuego
- VideojuegoDigital implementa Descargable
- Usuario 1 - 0..* Pedido
- Pedido 1 - 1..* LineaPedido (composición)
- LineaPedido 0..* - 1 Videojuego
- Usuario 1 - 0..* ListaFavoritos
- ListaFavoritos 0..* - 0..* Videojuego (agregación)

## Decisiones de diseño
1. Videojuego es abstracta porque no se pueden crear videojuegos genéricos
2. Descargable es interfaz porque solo los digitales se descargan
3. Pedido y LineaPedido usan composición porque la línea no existe sin el pedido

## Diagrama
![Diagrama ejercicio 4](../img/Captura%20de%20pantalla%202026-12-10%20125351.png)