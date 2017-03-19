# Configurando GIT

## Introducción
GIT es un software de control de version (https://es.wikipedia.org/wiki/Git).  Nosotros vamos a usar GIT para tener un control centralizado de los archivos que vamos a estar utilizando en este curso práctico. La idea es que cada quien va tener su propio Branch en el cual puede hacer sus cambios y subirlos y así todos podremos verlos y revisarlos. 

## Primeros pasos
Lo primero que tienes que hacer es crear tu propia cuenta de Github. Es facil y gratuito así que, haz click aquí para registrarte: https://github.com/join?source=header-home

### ¿Porqué necesito una cuenta?
La razón por lo cual necesitas una cuenta es para que puedas "colaborar" en un repositorio GIT. En este caso yo ya cree un repositorio git: https://github.com/danielamigos/csharpcasadeoracion

En este repositorio vemos El nombre del repositorio, una descripción y los archivos que tiene el repositorio, entre otras cosas:
[![](http://danielvalenzuela.com.mx/cdocs/2017-03-08%2017_12_10-danielamigos_csharpcasadeoracion_%20Repositorio%20con%20los%20archivos%20de%20nuestro%20curso%20.png)](http://danielvalenzuela.com.mx/cdocs/2017-03-08%2017_12_10-danielamigos_csharpcasadeoracion_%20Repositorio%20con%20los%20archivos%20de%20nuestro%20curso%20.png)

Ya que hayas creado tu cuenta, voy a necesitar que me lo manden, y así podré agregarlos como colaboradores en el repositorio.

### Visual Studio 
Para poder editar y correr los archivos de C#, vas a necesitar el Visual Studio, que es la herramienta que vamos a usar para desarrollar nuestras aplicaciones C#. Recomiendo que bajes la Visual Studio 2017 Community Edition. Es la última versión que acaba de salir y es gratuita (de hecho lo estoy descargando también por primera vez!) https://www.visualstudio.com/downloads/

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-08%2017_31_57-Downloads%20_%20Visual%20Studio%20Official%20Site.png)](http://danielvalenzuela.com.mx/cdocs/2017-03-08%2017_31_57-Downloads%20_%20Visual%20Studio%20Official%20Site.png)

### Clonar Repositorio en Visual Studio
El repositorio que está en Github se conoce como un repositorio remoto, porque está en la nube. Para poder trabajar en ese repositorio, necesitamos crear una copia local de repositorio y así trabajar en el repositorios localmente y luego sincronizarlo con el repositorio remoto. Entonces el proceso de crear una copia local del repositorio se llama clonar. Así que hay que abrir el Visual Studio e ir al apartado de "Team Explorer".

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_23_13-Página%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_23_13-Página%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)

Team Explorer es la pestaña donde vemos los repositorios. En este caso queremos clonar un repositorio de Github así que le picamos al vínculo de "Clonar"

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_27_06-P%C3%A1gina%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_27_06-P%C3%A1gina%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)

Para clonar un repositorio, nos piden 2 datos: el primero es la dirección del repositorio que vamos a clonar y el otro es el directorio donde se va crear y guardar el repositorio local. La dirección del repositorio lo podemos encontrar en la pagina de github:

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_34_37-danielamigos_csharpcasadeoracion_%20Repositorio%20con%20los%20archivos%20de%20nuestro%20curso%20.jpg)](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_34_37-danielamigos_csharpcasadeoracion_%20Repositorio%20con%20los%20archivos%20de%20nuestro%20curso%20.jpg)

Pegamos la dirección o URL del repositorio en el primer campo:

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_36_10-Página%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_36_10-Página%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)

Luego seleccionamos el directorio donde vamos a guardar el repositorio local. No tiene que ser el mismo directorio, lo pueden poner donde sea

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_38_55-P%C3%A1gina%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_38_55-P%C3%A1gina%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)

Lo último que queda es apretar el botón de "Clonar"

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_40_05-P%C3%A1gina%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2014_40_05-P%C3%A1gina%20de%20inicio%20-%20Microsoft%20Visual%20Studio.jpg)

Al finalizar la clonación, se te presentará el Explorador de soluciones. Debemos seleccionar la solución que vamos a usar. La solución termina en .sln

[![](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2015_01_19-Clipboard.jpg)](http://danielvalenzuela.com.mx/cdocs/2017-03-18%2015_01_19-Clipboard.jpg)




