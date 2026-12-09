# Valhalla

## IMPORTANTE

Subi los cambios en otro git que no es el mio, El mio es AndresFelipeOrozcoPaternina

## Modo de trabajo


Elegi Tailwind por la facilidad de poner los estilos, y ademas de no tener que usar un styles.css, si no que fue directamente en el index 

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

## Solucion 3 - Testimonios 

Para poder cambiar el color a poner el cursol encima, utilice hover para poder que se cambia este

## Capturas

### Vista móvil
![Vista móvil](./assets/img/Screenshot%20From%202026-12-09%2017-14-23.png)

### Vista de escritorio
![Vista de escritorio](./assets/img/Screenshot%20From%202026-12-09%2017-14-52.png)

### Validación W3C
![Validación W3C](./assets/img/Screenshot%20From%202026-12-09%2017-53-43.png)

