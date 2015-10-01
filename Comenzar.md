* **Instalar la herramienta Heroku Toolbelt:** Es el cliente de heroku.
[Heroku Toolbelt](https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up)
* **Sing In:** Desde el cliente hacer `heroku login`, te va a pedir mail y password de heroku.
* **Clonar la aplicacion de ejemplo:** `git clone https://github.com/heroku/node-js-getting-started.git`.
* **Crear una applicacion heroku:** Entrar al root del proyecto y ejecutar el comando `heroku create`, esto genera un repo remoto de git llamado heroku. Ahi es donde se desployará el proyecto.
* **Pushear la app a heroku:** `git push heroku master` esto deploya el proyecto. Para asegurarse de que desployo correctamente, usar el comando `heroku ps:scale web=1`. Para correr la app se puede ejecutar `heroku open`, se va a abrir un browser con la url del sitio.