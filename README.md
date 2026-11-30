# Tarea 9.2 - Implementación de un Pipeline en Jenkins con Docker

**Autor:** Badr Diboune El Wasmi
**Módulo 9:** Integración y despliegue continuo con Jenkins y Docker

## Descripción

Este proyecto documenta el despliegue de **Jenkins** en un contenedor **Docker** y la creación de un **pipeline** sencillo que simula las fases típicas de un flujo de CI/CD: compilación, pruebas y despliegue.

## Requisitos

- Windows con [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado y en ejecución (motor en estado *Engine running*)
- Navegador web
- Puertos `8080` y `50000` libres

## Pasos realizados

### 1. Arrancar Jenkins con Docker

Se descarga la imagen oficial `jenkins/jenkins:lts` y se lanza el contenedor en un solo comando (el `docker run` hace el *pull* automáticamente):

```bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

| Opción | Función |
|---|---|
| `-d` | Ejecuta el contenedor en segundo plano |
| `--name jenkins` | Nombre del contenedor |
| `-p 8080:8080` | Interfaz web de Jenkins |
| `-p 50000:50000` | Puerto para agentes de construcción |
| `-v jenkins_home:/var/jenkins_home` | Volumen para que los datos persistan |

Para obtener la contraseña inicial de administrador:

```bash
docker logs jenkins
```

![Arranque del contenedor](images/pantallazo-docker-run.png)

### 2. Configuración inicial

1. Acceder a `http://localhost:8080`.
2. Pegar la contraseña inicial en la pantalla **Unlock Jenkins** y pulsar *Continue*.
3. Elegir **Install suggested plugins** y esperar a que termine la instalación.
4. Crear el usuario administrador.
5. Confirmar la URL de la instancia (`http://localhost:8080/`) con *Save and Finish*.
6. Pulsar **Start using Jenkins**.

![Jenkins funcionando](images/pantallazo1.png)

### 3. Crear el pipeline

1. En el panel principal, pulsar **Nueva Tarea**.
2. Escribir el nombre de la tarea (`BDIB523 TAREA`).
3. Seleccionar el tipo **Pipeline** y pulsar **OK**.
4. Añadir una descripción: *"Imprime mensajes para simular las fases típicas de un flujo de CI/CD."*

![Creación del pipeline](images/pantallazo2.png)

### 4. Script del pipeline

En la sección **Pipeline**, con la definición **Pipeline script** y **Use Groovy Sandbox** marcado, se introduce el siguiente script:

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Compilando...'
            }
        }
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Desplegando...'
            }
        }
    }
}
```

**Explicación:**

- `agent any`: el pipeline puede ejecutarse en cualquier agente disponible (aquí, el propio contenedor de Jenkins).
- `stages`: define tres etapas que se ejecutan en orden: **Build**, **Test** y **Deploy**.
- `echo`: imprime un mensaje en la salida de consola. En un proyecto real, cada `echo` se sustituiría por comandos reales (`mvn package`, `mvn test`, un script de despliegue, etc.).

Para terminar, pulsar **Save**.

### 5. Ejecución del pipeline

1. En el menú lateral, pulsar **Construir ahora** (*Build Now*).
2. Comprobar en el historial de ejecuciones que el build aparece en verde.
3. Abrir la **Console Output** para ver el detalle.

La salida de consola muestra las tres etapas ejecutadas correctamente y termina con:

```
Finished: SUCCESS
```

![Ejecución exitosa](images/pantallazo3.png)

## Resultado

El pipeline se ejecuta correctamente: las tres etapas (**Build**, **Test**, **Deploy**) se completan sin errores y el estado final del trabajo es **SUCCESS**.

## Comandos útiles

```bash
docker ps                 # Ver contenedores en ejecución
docker logs jenkins       # Ver los logs de Jenkins
docker stop jenkins       # Detener el contenedor
docker start jenkins      # Volver a arrancarlo
docker rm -f jenkins      # Eliminar el contenedor (los datos siguen en el volumen)
```

## Tecnologías

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Groovy](https://img.shields.io/badge/Groovy-4298B8?style=for-the-badge&logo=apachegroovy&logoColor=white)
