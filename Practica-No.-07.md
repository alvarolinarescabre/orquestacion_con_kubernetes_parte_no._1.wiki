# Práctica No. 7

- Creé un **Pod** **Nginx**.
- Publique el anterior **Pod**.
- Ahora cree un **Pod** con `alpine` y cómo argumento utilice `sleep inifinity`.
- Entre al **Pod** de `alpine` e instale el paquete de `curl`, para ello ejecute lo siguiente:
```bash
$ apk update
$ apk add curl
$ curl --version
```
- Ahora desde el **Pod** de `alpine` acceda al **Pod** de **Nginx**, esto por medio del **Service**.
- Revise el log del **Pod** de **Nginx**.
- Elimine ambos **Pod**.
