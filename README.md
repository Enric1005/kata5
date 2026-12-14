# Kata5

### 👥 Autor
[Enrique Sosa Ojeda](https://github.com/Enric1005)

## 1. Objetivo de la entrega

Proyecto Java para practicar el **balanceo de carga y el descubrimiento de servicios**. Hay dos servicios web Fibonacci y factorial, de los que se arrancan varias instancias. Cada instancia se registra en Consul, y Nginx reparte las peticiones entre las instancias disponibles de cada servicio.

Cada respuesta incluye la cabecera `X-Node`, que permite ver qué instancia ha atendido la petición.

## 2. Cómo compilar y ejecutar

1. Generar los `.jar` de los cuatro módulos con Maven, desde IntelliJ IDEA o ejecutando `mvn package` en cada carpeta.
2. Con Docker en marcha, desde una terminal Bash, arrancar Consul, Nginx y las cinco instancias:

```bash
cd load-balancer
./start.sh
```

3. Ejecutar el `Main` de `fibonacci-client` o `factorial-client` para enviar peticiones continuamente.

| Elemento | Dirección |
|---|---|
| Fibonacci (a través de Nginx) | `http://localhost:8080/api/v1/fibonacci/?n=10` |
| Factorial (a través de Nginx) | `http://localhost:8080/api/v1/factorial/?n=10` |
| Panel de Consul | `http://localhost:8500` |

Para detenerlo, pulsar `Ctrl+C` y ejecutar `docker compose down` en `load-balancer/`.

## 3. Dependencias y versión de JDK

- JDK: Oracle OpenJDK 27 (los módulos compilan con nivel Java 25)
- Gestor de dependencias: Maven
- Javalin 7.2.4, Gson 2.14.0 y slf4j-simple 2.0.20 (servicios)
- Docker con Docker Compose
- Imágenes: `hashicorp/consul:2.1.0` y `nginx:stable`

## 4. Estructura de la entrega y clases principales

```
Kata5/
├── fibonacci-service/
│   ├── src/main/java/kata5/
│   │   ├── Main.java
│   │   └── Webservice.java
│   └── pom.xml
├── fibonacci-client/
│   ├── src/main/java/kata5/
│   │   └── Main.java
│   └── pom.xml
├── factorial-service/
│   ├── src/main/java/kata5/
│   │   ├── Main.java
│   │   └── Webservice.java
│   └── pom.xml
├── factorial-client/
│   ├── src/main/java/kata5/
│   │   └── Main.java
│   └── pom.xml
├── load-balancer/
│   ├── check
│   ├── compose.yaml
│   ├── start.sh
│   └── webservice.conf
├── .gitignore
└── README.md
```

- **`Webservice`** (servicios): expone el cálculo y la ruta `/health`, y registra la instancia en Consul.
- **`Main`** (servicios): recibe como argumentos el identificador, el host, el puerto y la URL de Consul.
- **`Main`** (clientes): envía una petición cada 100 ms y muestra qué instancia responde. El cliente de Fibonacci es síncrono y el de factorial, asíncrono.
- **`compose.yaml`**: levanta los contenedores de Consul y Nginx.
- **`webservice.conf`**: configura Nginx para localizar las instancias mediante el DNS de Consul.
- **`start.sh`**: arranca los contenedores, tres instancias de Fibonacci (8081–8083) y dos de factorial (8084–8085).
- **`check`**: URLs de Consul para consultar el estado de ambos servicios.

Paquete base: `kata5`.

## 5. Flujo Git usado

- **Ramas:** `master` y `develop`.
- **Proceso:** la estructura del proyecto se creó en `master`; el servicio factorial se añadió en `develop` y se integró en `master` mediante un merge, que se subió a GitHub.

## 6. Vídeo explicativo

▶️ [Ver vídeo](https://www.youtube.com/watch?v=n629rEe3YEY)
