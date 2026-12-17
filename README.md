# Nuvora

Widgets de escritorio para Linux con efecto de **cristal líquido**, esquinas redondeadas y todo personalizable.

> Estado: en desarrollo.

## Versiones

- **Nuvora Nova**: hecha en Rust con [iced](https://iced.rs).
- **Nuvora Core**: hecha en GTK4.

## Características

- **Widget de reloj** con varias formas: hora grande con fecha larga, día de la semana arriba, o hora con fecha corta.
- **Estilos de texto**: Terminal, Aurora, Eclipse y más.
- **12 formas de ventana** con cristal líquido, de reloj analógico a ficha de calendario.
- **Colores**: el color de acento lo eliges tú.
- **Transparencia** y **cristal líquido** ajustables con barras deslizantes.
- **Extensiones de la comunidad**: añade formas, estilos de texto, ventanas y colores nuevos desde el final de cada sección.
- Cada opción muestra su nombre; con clic derecho ves su descripción y su autor.
- Navegación con desplazamiento en las cuatro direcciones y botones redondeados.

## Pestañas

| Pestaña | Qué hace |
|---|---|
| Nuvora | Inicio de la app |
| Widgets | Formas del reloj, estilo de texto, formas de la ventana, colores y transparencia |
| Personalización | Ajustes generales de la apariencia |

## Compilar (Nuvora Nova)

```bash
git clone https://github.com/SMT1309/Nuvora-una-app-de-widgets
cd Nuvora
cargo run --release
```

Requiere tener [Rust](https://rustup.rs) instalado.

## Nota sobre el desenfoque

La ventana translúcida con esquinas redondeadas funciona en cualquier escritorio con compositor. El desenfoque del fondo depende de tu compositor (por ejemplo, picom con blur activado en XFCE). Sin él, el cristal se imita con degradados y brillos.

## Extensiones

Las extensiones de la comunidad se instalan desde la tarjeta "Añadir extensión" de cada sección. El formato de las extensiones está por definir.

## Licencia

GPLv3. Consulta el archivo `LICENSE`.
