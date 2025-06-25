## Extrayendo la traducción

[Video demostrativo](https://github.com/user-attachments/assets/54b4d488-55fa-4e04-8b5a-e37a87767359)

Para extraer el archivo de traducción a un mod, debemos ir primero a `Taller`, luego a `Administrar mods` y a continuación elegimos el **mod** que queremos hacerle la traducción.
Primero se recomienda activarlo y luego le hacemos clic en `Información`, como se muestra en la siguiente imagen.

![image](https://github.com/user-attachments/assets/55599f85-ce41-4283-9e1a-a3a7b0dc8adf)

Ahora mismo tenemos que extraer el archivo de traducción.
En este punto vamos a referirnos a él, como "archivo de localización", para extraerlo podemos hacerlo haciéndole clic en "Extraer traducción".

![image](https://github.com/user-attachments/assets/b8ea748c-8945-403a-840d-0ad0aedcd1cf)

Al usar la opción "Extraer traducción" se creara un archivo .hjson y se nos abrira la carpeta en el que está, el cual dentro contiene todo el archivo de localización el cual nos servira para traducir el mod completo, permitiendote traducir el mod que quieras

![image](https://github.com/user-attachments/assets/3f89e539-b0c7-41f8-8f6c-700cfafabb02)

**Como recomendación, guarda la versión en ingles. Esto ayudará a actualizar la traducción fácilmente si el mod cambia en el futuro.**

## Empezando la traducción
Para editar este archivo, necesitas una de estas herramienta de edición de texto.
* `Visual Studio Code` (más completo, ideal si ya tienes un poco de experiencia editando archivos de Terraria).
* `Notepad++` (más simple, ideal si es tu primera vez editando archivos de Terraria).
* `Bloc de notas` (funciona, pero no es tan cómodo).

Cuando abras el archivo .hjson, verás algo parecido a esto:

```hjson
#This file automatically update with entries for new content after a build and reload.

TownNPCMood: {
	MasterChef: {
		// Content: I can cook here so I'm fine.
		// NoHome: When I came here I expected a house with a table and a chair.
		// LoveSpace: It's lovely not having donkeys all around me.
```

¡No te asustes! Ahora te explicamos cómo leerlo y qué puedes (y no puedes) modificar.
En el archivo verás frases en inglés y muchas líneas con símbolos como llaves `{}` o corchetes `[]`. Es importante saber esto:

##  ⚠¿Qué NO se debe cambiar?⚠
Al momento de traducir, hay ciertos elementos que **no deben ser modificados**, ya que son esenciales para que la traducción funcione correctamente:

* **Lo que esta antes de los dos puntos `:`**

Es la clave de localización.
Piensa en ella como una dirección o nombre de archivo interno.
No se traduce ni se toca. Solo modifica el texto a la derecha.
```hjson
Talk1: Hello! → Talk1: ¡Hola!
```

* **Las llaves `{}`, corchetes `[]` y otros símbolos como `@`**

Se usan para insertar valores dinámicos, como nombres de enemigos, jugadores o estadísticas.
No debes eliminarlos ni modificarlos.
```hjson
Down: "{0} has been defeated!" → Down: "¡{0} ha sido derrotado!"
```
Aquí {0} se reemplaza automáticamente por un nombre (como el de un jefe o jugador). ¡No debes borrarlo ni cambiarlo!

* **Las comillas `"`**

Todo el texto que se traduce debe permanecer dentro de comillas sí es que tiene.
Además, si el texto contiene símbolos como 
`{}` o `[]`, las comillas ayudan a evitar errores de formato.

* **Los espacios en blanco ` `**

Puede que sean necesarios si es una continuación de un texto.
normalmente acompañados de unas comillas
```hjson
Scan: " scanned..." → Scan: " escaneado..."
```

## Añadiendo una traducción al proyecto
Una vez que hayas terminado de traducir tu archivo .hjson, el siguiente paso es agregarlo al repositorio del proyecto para que sea parte oficial del mod.
Para ello, toma tu archivo de localización es-ES ya editado:

![ArchivoTraducción](https://github.com/user-attachments/assets/afd8b0b0-70b3-4e2f-829d-baa624153fcc)

Entra a la carpeta [Localization](https://github.com/Elocura/TmodloaderESPcomunidad/tree/main/TmodloaderESPcomunidad/Localization) del proyecto.
Allí verás otras traducciones organizadas por nombre de mod.
Si estás usando GitHub en el navegador, haz clic en el botón "Add file" → "Upload files".
Luego arrastra tu archivo .hjson o selecciónalo
Finalmente, baja hasta el final de la página y haz clic en "Commit changes" para guardar.

Otro método seria enviar tu aporte por discord si se te complica por aquí. [Invitación a nuestro servidor de discord](https://discord.gg/zGNTc8cUr3)

Y bien, solo queda esperar la [revisión](https://github.com/Elocura/TmodloaderESPcomunidad/wiki/%5BGu%C3%ADa%5D-%C2%A1Como-aportar-tu-traducci%C3%B3n-al-proyecto!#revisi%C3%B3n-de-tu-aporte)

## Editando/corrigiendo una traducción existente
Esto es muy sencillo. Solo tienes que ir al apartado [Localization](https://github.com/Elocura/TmodloaderESPcomunidad/tree/main/TmodloaderESPcomunidad/Localization) 
hacer clic en cualquier traducción, y dentro verás unos íconos como estos:

![image](https://github.com/user-attachments/assets/1d64f49e-830c-4b60-bb67-ce831cd323cc)

El ícono marcado en rojo es el que nos interesa. Al editar, no te debería costar mucho manejarte, ya que es muy similar a usar Visual Studio, Notepad++ o incluso el Bloc de notas.

Ten en cuenta el que no se puede cambiar

## Revisión de tu aporte
En este apartado revisamos la calidad de tu traducción y qué cosas podrían ajustarse al momento de su publicación.
No nos importa si usas herramientas como traductores, siempre y cuando la relación entre elementos sea coherente, con una traducción mejor posible.

Ten en cuenta el [que NO se debe cambiar](https://github.com/Elocura/TmodloaderESPcomunidad/wiki/%5BGu%C3%ADa%5D-%C2%A1Como-aportar-tu-traducci%C3%B3n-al-proyecto!#qu%C3%A9-no-se-debe-cambiar).

Por ejemplo: si un ítem se llama Dulce helado, pero luego un NPC lo menciona como Caramelo helado, aunque signifiquen lo mismo, puede generar confusión en el jugador.

Queremos evitar ese tipo de errores. Para eso estamos nosotros o cualquier usuario que detecte y corrija estos errores.
