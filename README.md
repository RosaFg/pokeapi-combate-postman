# PokéAPI: pruebas de combate

Pruebas de API hechas con **Postman** sobre [PokéAPI](https://pokeapi.co), una API pública y gratuita que no necesita clave.

**Última ejecución local:** 10 peticiones y 30 comprobaciones, 0 fallos.

## Qué se prueba

| Carpeta | Casos |
|---|---|
| Tipos | Los 18 tipos principales, ventajas de fuego y agua, inmunidades de fantasma y error 404 |
| Movimientos | Potencia, precisión, PP y nombre en español de Rayo, su clase de daño y error 404 |
| Habilidades y naturalezas | Habilidad static y naturaleza adamant |

Todas las peticiones comprueban también que la respuesta llegue en menos de 5 segundos. Algunas usan datos de una respuesta anterior, así que conviene ejecutar la colección completa y en orden.

## Captura

<img src="docs/reporte.png" width="700" alt="Reporte de la ejecución sin fallos">

## Cómo ejecutarlo

**En Postman:** pulsa *Import*, elige `postman/coleccion.json` y ejecuta la colección con *Run*.

**En la terminal**, con Node.js instalado:

```powershell
npm install
npm test
```

Para crear un reporte HTML en `reporte/index.html`:

```powershell
npm run report
```
