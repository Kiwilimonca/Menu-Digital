# Menu-Digital

## Grupos reutilizables de adicionales

Los grupos se definen una sola vez en `addonGroups` al inicio de `script.js`. Cada grupo tiene un `id` único, un nombre, una lista de categorías y sus adicionales con precio. Los productos de esas categorías reciben el grupo automáticamente. Por ejemplo, el grupo `adicionales-jugos` ya se aplica a `Jugos Básicos` y `Jugos duplicados`.

```js
{
  id: 'adicionales-desayuno',
  name: 'Adicionales de desayuno',
  categories: ['Sandwiches'],
  addons: [
    { name: 'Nombre del adicional', price: 1 }
  ]
}
```

Para asignar un grupo a un producto sin aplicarlo a toda su categoría, selecciona el grupo en el formulario de administración. El código generado para ese producto incluirá `addonGroupIds`. Los adicionales que ya estén en `product.addons` siguen funcionando y pueden complementar o reemplazar por nombre a los del grupo.

La administración genera código para copiar en `script.js`; los cambios no se guardan automáticamente en un servidor.
