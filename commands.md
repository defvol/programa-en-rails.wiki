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
