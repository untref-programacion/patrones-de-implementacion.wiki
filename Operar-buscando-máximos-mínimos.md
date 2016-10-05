Este partón implica agregar elementos a un objeto, pudiendo memorizar cuál fue el mayor. Generalmente se hace de la siguiente manera:

```java
public void agregar(int elemento) {
  // verificaciones anteriores al agregado del elemento
  if (elemento > this.elementoMayor) {
    this.elementoMayor = elemento;
  }
  // resto de la operatoria para agregar el elemento
}
```

Como se puede ver, es necesario tener un atributo dentro del objeto para alojar el valor del `elementoMayor`, que se irá actualizando conforme continúe la ejecución del programa.