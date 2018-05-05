# Herencia de Templates

Para usar la herencia de templates de este proyecto, simplemente se debe rellenar un html como el siguiente:
```
{% extends "base.html" %}

{% block title %}{% endblock %}

<!— Descomentar si no se quiere mostrar usuario en el header de la página
{% block user %}{% endblock %}
—>

{% block content%}
{% endblock %}
```

## Bloques

Django para la herencia entre templates provee cosas llamadas bloques. Estos encierran código en un archivo, el cual puede ser _overriden_ si es que se usan los mismo bloques en un template que extiende al template original.

La extención de templates se hace con ``{% extends "base.html" %}``. Recordar que si los usan, deben cargar librerías estáticas y/o bootstrap en todos los templates que usan, pues estos no son heredados desde los templates base.

En el template ``base.html``, se encuentran definidos tres bloques:
* ``title``: El texto definido en este bloque se convertirá en el título de la página
* ``user``: El html de este bloque reemplazará a la sección de usuario en el header. Recomendado sólo para evitar que se muestre esta sección, pues en el template ya se encuentra implementado.
* ``content``: Todo el contenido de este bloque se mostrará en el cuerpo de la página.