A continuación mostraremos los métodos utilizados para la eliminación de un registro dentro de nuestro proyecto:

**Método eliminarRegistro. **
*Pide ID y pregunta si se desea eliminar.*

![](https://scontent.ftij2-1.fna.fbcdn.net/v/t1.15752-9/263367368_424010012689923_998700831118961331_n.png?_nc_cat=105&ccb=1-5&_nc_sid=ae9488&_nc_ohc=Qu-A1b29UZoAX-rkloQ&tn=_8qnnBBBxUNn2nv-&_nc_ht=scontent.ftij2-1.fna&oh=47b63787835524414cd88406e0684f5e&oe=61D52A6D)

**Método eliminarNodo. **
*Se encarga de recorrer el arbol y asignarle valores nulos al nodo eliminado recorriendo los nodos hijos.*

![](https://scontent.ftij2-1.fna.fbcdn.net/v/t1.15752-9/263599456_1287172341751467_5056497070471012138_n.png?_nc_cat=110&ccb=1-5&_nc_sid=ae9488&_nc_ohc=kYbvkiNR3qYAX_gG73x&_nc_ht=scontent.ftij2-1.fna&oh=05e330fddbb1691d28b6baaa6c2c0084&oe=61D7F9C4)

**Método obtenerReemplazo. **
*Se encarga de buscar que valores/nodo sigue del eliminado para poder sustituirlo*

![](https://scontent.ftij2-1.fna.fbcdn.net/v/t1.15752-9/263285518_437247887860800_308664097395525575_n.png?_nc_cat=102&ccb=1-5&_nc_sid=ae9488&_nc_ohc=DhjR86dQGxgAX9gEodq&_nc_ht=scontent.ftij2-1.fna&oh=0b027dba0d85bed9eb02ddd9ae0a7f4e&oe=61D7B2F9)