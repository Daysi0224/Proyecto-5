# Conversor de unidades

**Proyecto 5** · Programa de consola hecho en PSeInt

Un conversor de unidades que se maneja con un menú numérico. Cubre ocho categorías (temperatura, longitud, peso, volumen, tiempo, velocidad, área y energía) y convierte en los dos sentidos: de A a B y de B a A. Todo lo que se escribe se valida, así que si alguien teclea una letra o una opción que no existe, el programa avisa y vuelve a preguntar en lugar de romperse.

## Qué convierte

| # | Categoría   | Unidades                          |
|---|-------------|-----------------------------------|
| 1 | Temperatura | Grados Celsius ↔ grados Fahrenheit |
| 2 | Longitud    | Metros ↔ pulgadas, y kilómetros ↔ metros |
| 3 | Peso        | Kilogramos ↔ libras               |
| 4 | Volumen     | Litros ↔ mililitros               |
| 5 | Tiempo      | Horas ↔ minutos                   |
| 6 | Velocidad   | km/h ↔ m/s                        |
| 7 | Área        | Hectáreas ↔ metros cuadrados      |
| 8 | Energía     | Kilojulios ↔ julios               |

Longitud es la única categoría con un submenú, porque tiene dos pares de unidades.

## Requisitos

- [PSeInt](https://pseint.sourceforge.net/) (versión de escritorio) o PSeInt Web.
- No usa librerías ni archivos externos.

## Cómo ejecutarlo

1. Abre PSeInt.
2. Carga el archivo `mi_algoritmo.psc` o pega el código en un archivo nuevo.
3. Pulsa **Ejecutar** (F9 en la versión de escritorio).
4. Sigue el menú que aparece en la consola.

## Cómo se usa

1. Elige una categoría del menú principal (`0` para salir).
2. Si elegiste Longitud, escoge también cuál de las dos conversiones quieres.
3. Elige la unidad de origen. Con `0` regresas al menú anterior.
4. Escribe el valor. Los decimales van con **punto** (por ejemplo `2.5`).
5. El programa muestra el resultado y te devuelve al menú principal, listo para otra conversión.

### Ejemplo

```
CONVERSOR DE UNIDADES
1. Temperatura
2. Longitud
3. Peso
4. Volumen
5. Tiempo
6. Velocidad
7. Area
8. Energia
0. Salir
> 1

Elige la unidad de origen
1. grados Celsius
2. grados Fahrenheit
0. Volver
> 1
Ingresa el valor en grados Celsius (usa punto decimal).
> 25
Resultado: 25 grados Celsius = 77 grados Fahrenheit
```

Si se escribe algo que no es un número, el programa lo rechaza y pide el dato otra vez:

```
> abc
Escribe un numero valido. Ejemplo: 2.5
```

## Fórmulas utilizadas

| Conversión                 | Relación                               |
|----------------------------|----------------------------------------|
| °C → °F                    | °F = °C × 9/5 + 32                     |
| °F → °C                    | °C = (°F − 32) ÷ 9/5                   |
| Metros → pulgadas          | 1 pulgada = 0.0254 m                   |
| Kilómetros → metros        | 1 km = 1000 m                          |
| Kilogramos → libras        | 1 lb = 0.45359237 kg                   |
| Litros → mililitros        | 1 L = 1000 mL                          |
| Horas → minutos            | 1 h = 60 min                           |
| km/h → m/s                 | 1 m/s = 3.6 km/h                       |
| Hectáreas → metros cuadrados | 1 ha = 10 000 m²                     |
| Kilojulios → julios        | 1 kJ = 1000 J                          |

## Cómo funciona por dentro

La idea central es que casi todas las conversiones se pueden escribir con la misma fórmula:

```
resultado = valor * factor + ajuste
```

Para ir en sentido contrario basta con deshacer esos dos pasos:

```
resultado = (valor - ajuste) / factor
```

La temperatura es el único caso con `ajuste` distinto de cero (32); en todas las demás el ajuste es `0`. Gracias a eso, una sola rutina (`ConvertirUnidades`) sirve para todas las categorías y solo cambian los datos que se le pasan.

### Subprocesos

| Subproceso | Para qué sirve |
|------------|----------------|
| `EsDecimal(entrada)` | Revisa, carácter por carácter, si un texto es un número válido: solo dígitos, a lo mucho un punto decimal y un signo `-` únicamente al inicio. Funciona igual si `Subcadena` cuenta desde 0 o desde 1. |
| `LeerNumero` | Lee lo que escribe el usuario hasta que `EsDecimal` lo acepta, y lo convierte a número real. |
| `LeerOpcion(maximo)` | Pide una opción de menú y solo acepta enteros entre `0` y `maximo`. |
| `CalcularConversion(valor, factor, ajuste, origen)` | Aplica la fórmula directa o la inversa según la unidad de origen elegida. |
| `ConvertirUnidades(unidadA, unidadB, factor, ajuste)` | Muestra el submenú de unidades, pide el valor, calcula e imprime el resultado. |
| `MenuLongitud` | Submenú propio de Longitud (metros/pulgadas o kilómetros/metros). |
| `ConversorDeUnidades` | Proceso principal: dibuja el menú y reparte a cada categoría hasta que se elige `0`. |

## Cómo agregar una conversión nueva

1. En el menú principal, agrega la línea con su número (por ejemplo `Escribir "9. Presion";`).
2. Sube el máximo en la lectura de la opción: `LeerOpcion(8)` pasa a `LeerOpcion(9)`.
3. En el `Segun categoria`, agrega el caso nuevo:

   ```
   9:
       ConvertirUnidades("bar", "pascales", 100000, 0);
   ```

Con eso ya queda funcionando en los dos sentidos, sin tocar nada más.

## Limitaciones

- Solo se aceptan decimales con punto. La coma, la notación científica (`1e3`) y el signo `+` se rechazan.
- Cada categoría tiene pares de unidades fijos; no se puede convertir, por ejemplo, de kilómetros a pulgadas directamente.
- Se hace una conversión por vuelta: después de mostrar el resultado se regresa al menú principal.
- Los textos del programa van sin tildes ni eñes para evitar problemas de codificación en la consola de PSeInt.

## Capturas de pantalla

<!-- Reemplaza estas rutas por tus capturas -->

![Menú principal](capturas/menu-principal.png)

![Conversión de temperatura](capturas/conversion-temperatura.png)

![Validación de entrada](capturas/validacion.png)

## Código fuente

El código completo está en este gist: https://gist.github.com/Daysi0224/58a7fddb68246175515b4369ad191c4f

## Autor

- **Nombre:** _______________
- **Matrícula:** _______________
- **Asignatura:** _______________
