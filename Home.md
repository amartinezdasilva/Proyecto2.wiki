``Para realizar este proyecto primero vamos a usar la plantilla que trae android studio de la activity maps. Solo con el uso de esta plantilla podriamos acceder al mapa aunque nos faltarian nuestra marca, nuestra localización, calcular la distancia a la marca, el circulo que envuelve a esta etc.

Para empezar crearemos la marca en el punto que nosotros queramos, para eso le daremos unas coordenadas exactas las cuales son latitud u longitud. Las coordenas las definiremos en dos variables y las llamaremos en los metodos necesarios, creamos el objeto "garaje" que es donde he puesto mi marca y a donde asocio esas coordenas y después las añadimos con addMArker indicando la posición y el titulo de esta. Al acabar el proyecto esta marca solo se deberá mostrar cuando estemos situados a menos de 20 metros de distancia, asi que a no ser que estemos a esa distancia la marca se mostrará marcaP.setVisible(false);.

También no nos podemos olvidar de todos los permisos necesarios para el funcionamiento del proyecto, y necesitaremos también la api de google para que funcione.

Otra parte de este proyecto es que la marca este dentro de un círculo el cual tenga un radio de unos 100 metros , lo unico que tenemos que hacer es buscar unas coordenas cercanas a la marca y usarlas como centro del circulo y indicarle el radio eso se hace con el siguiente codigo:
  
> CircleOptions circleOptions = new CircleOptions()
>                 .center(center)
>                 .radius(radius)
>                 .strokeColor(Color.parseColor("#0D47A1"))
>                 .strokeWidth(4)
>                 .fillColor(Color.argb(```32, 33, 150, 243));

>   Circle circle = mMap.addCircle(circleOptions);

Tras esto necesitamos saber a cuanto esta nuestra marca de nosotros para ello lo primero es saber nuestra localización para lo cual necesitaremos los permisos adecuados, y calcular nuestra posición respecto a la de la marca.

 > private void updateUI(Location loc) {
>         if (loc != null) {
>             Latitud = loc.getLatitude();
>             Longitud = loc.getLongitude();
>         } else {
>             Toast.makeText(this, "Latitud y Longitud desconocidas", Toast.LENGTH_LONG).show();
>         }
>     }

Con este metodo estamos recogiendo nuestra latitud y longitud y guardandolo en las variables Latitud y Longitud, con los cuales luego calcularemos nuestra localización y la distancia a la marca.
Para este último creamos el método calcularDis() en el que tendremos que dar el radio de la tierra en la variable earthRadius y comparar nuestra latencia y longitud con la de la marca y realizar los calculos necesarios. 

Y por último llamamos al método calcularDis() y updateUI(lastLocation) en el método onMapClick, para que asi cada vez que pulsemos el mapa nos devuelva los metros a los que estamos de la marca.
