## Instalaciones

Instalar una versión de ruby y rails
```bash
rvm install 2.1.2
rvm use 2.1.2
gem install rails -v 4.2.2
```

Referencia: https://rvm.io/rvm/basics

## Comandos de Rails

Crear una app, generar los recursos User y Tweet, y correr las migraciones de la base de datos
```bash
rails new nueva-app
rails generate scaffold User email:string
rails generate scaffold Tweet body:text user_id:references
rake db:migrate
```

Instalar dependencias y levantar el servidor
```bash
bundle install
rails server
```

Abrir la consola
```bash
rails console
```

Referencia: http://guides.rubyonrails.org/command_line.html

## Usando Git para el control de versiones del código

Preparar los archivos modificados para guardarse en el commit
```bash
git add .
git commit -m "Add files for blah blah blah"
```

Subir cambios al origen (en nuestro caso GitHub)
```bash
git push origin
```

Referencias: https://training.github.com/kit/downloads/es/github-git-cheat-sheet.pdf

## Creando y subiendo apps a Heroku

Registro y creación de app en heroku
```bash
heroku login
heroku create
```

Subir a heroku (previamente se tienen que registrar)
```bash
git push heroku
```

Correr una migración en heroku
```bash
heroku run rake db:migrate
```

Referencia: https://devcenter.heroku.com/articles/heroku-command