# Valhalla

## Modo de trabajo

El trabajo se hizo por Tailwind v3.14.17, se instalo por medio de CDN, por esto se declara los valores en el mismo index.html

```
<!doctype html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <h1 class="text-3xl font-bold underline">
    Hello world!
  </h1>
</body>
</html>

```

```
<!doctype html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            
          }
        }
      }
    }
  </script>
</head>
<body>
  <h1 class="text-3xl font-bold underline **text-clifford**">
    Hello world!
  </h1>
</body>
</html>

```

## Solucion 1 - NavBar

Por la metolodogia del proyecto se hizo el mobile first por medio de details y summary con un lg:hidden que hace que desaparezca este cunado no se este utilizando 

## Solucion 2 - Servicios y Nosotros

Para poder dividir el apartado en dos utilice md:grid-cols-2 esto para que se pueda dividir y cuando se en movil se ponga todo en una columna