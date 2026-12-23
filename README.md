# Menu-Digital

## Grupos reutilizables de modificadores

En la zona de administración, usa **Crear grupo** para definir el nombre, las categorías y las opciones con precio adicional (una por línea con formato `Nombre: Precio`). Los productos de las categorías seleccionadas reciben el grupo automáticamente; también puedes asignarlo manualmente en el formulario de un producto. El grupo `adicionales-jugos` ya se aplica a `Jugos Básicos` y `Jugos duplicados`.

Al guardar un grupo, la administración actualiza una vista previa del arreglo `addonGroups`. Copia el arreglo generado y reemplaza la declaración `const addonGroups = [...]` al inicio de `script.js` para publicarlo para todos los clientes. Como el sitio es estático y no tiene backend, los cambios del panel por sí solos no se guardan ni se publican. Los adicionales individuales existentes en `product.addons` siguen funcionando y pueden complementar o reemplazar por nombre a los de un grupo.
