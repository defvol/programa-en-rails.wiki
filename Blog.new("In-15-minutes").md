Crea una Rails app
```bash
$ rails new blog
$ cd blog
$ bundle install --without production
$ rails s
=> Rails 4.2.2 application starting in development on http://localhost:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
[2015-10-15 09:04:28] INFO  WEBrick 1.3.1
[2015-10-15 09:04:28] INFO  ruby 2.1.5 (2014-11-13) [x86_64-darwin11.0]
[2015-10-15 09:04:28] INFO  WEBrick::HTTPServer#start: pid=58508 port=3000
```

Que pueda administrar blog posts
```bash
$ rails generate scaffold Post title body:text
$ bundle exec rake db:migrate
$ open http://localhost:3000/posts
$ rails server
```

![Listing posts](https://raw.githubusercontent.com/rodowi/programa-en-rails/master/wiki/blog-01-posts.jpg)

![Editing posts](https://raw.githubusercontent.com/rodowi/programa-en-rails/master/wiki/blog-02-edit.jpg)

Rails automáticamente abstrae las tareas sobre la base de datos
```bash
Started POST "/posts" for ::1 at 2015-10-15 09:10:00 -0500
Processing by PostsController#create as HTML
  Parameters: {"utf8"=>"✓",
"authenticity_token"=>"+7vAi5/3YS5/a++ecLf00baryotymXeWyj0pQLjxcnGM5IXHxmHTw6se1Jt8VO3nJb4czyrr0mHhT2g/w==", "post"=>{"title"=>"Temas optativos para el taller", "body"=>"Algunos temas que se me ocurren son: en tiempo real, pagos en línea, construcción de API."}, "commit"=>"Create Post"}
  (0.1ms)  begin transaction
  (0.7ms)  INSERT INTO "posts" ("title", "body", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["title", "Temas optativos para el taller"], ["body", "Algunos temas que se me ocurren son: en tiempo real, pagos en línea, construcción de API."], ["created_at", "2015-10-15 14:10:00.214968"], ["updated_at", "2015-10-15 14:10:00.214968"]]
  (1.3ms)  commit transaction
Redirected to http://localhost:3000/posts/1
Completed 302 Found in 13ms (ActiveRecord: 2.1ms)
```

Pero a un artículo no le puede faltar título o contenido
```ruby
# app/models/post.rb
class Post < ActiveRecord::Base
  has_many :comments
  validates_presence_of :body, :title
end
```

![Validating posts](https://raw.githubusercontent.com/rodowi/programa-en-rails/master/wiki/blog-03-validation.jpg)

Mejoremos el layout del post modificando el template ERB
```html
<!-- app/views/posts/show.html.erb -->
<h2><%= link_to_unless_current @post.title, @post %></h2>
<%= simple_format @post.body %>
```

Y mejoramos nuestro código usando partials
```bash
$ touch app/views/posts/_post.html.erb
```

Movemos parte del código previamente en `app/views/posts/show.html.erb` a `_post.html.erb`
```html
<!-- app/views/posts/_post.html.erb -->
<h2><%= link_to_unless_current post.title, post %></h2>
<%= simple_format post.body %>
```

y cargamos el partial en `app/views/posts/show.html.erb`
```html
<%= render :partial => @post %>
<%= link_to 'Edit', edit_post_path(@post) %> |
<%= link_to 'Back', posts_path %>
```

No puede haber blog sin sección de comentarios
```bash
$ rails g resource Comment post:references body:text
$ bundle exec rake db:migrate
```

Un post puede tener muchos comentarios
```ruby
# app/models/post.rb
class Post < ActiveRecord::Base
  has_many :comments
  validates_presence_of :body, :title
end
```

Pero los comentarios sólo se deberían crear si pertenecen a un Post
```bash
$ rake routes
$ vim config/routes.rb
$ rake routes
```
```ruby
# config/routes.rb
Rails.application.routes.draw do
  resources :posts do
    resources :comments, :only => [:create]
  end
end
```

Agregamos una sección para comentarios en `app/views/posts/show.html.erb`:

```html
<p id="notice"><%= notice %></p>

<%= render :partial => @post %>

<%= link_to 'Edit', edit_post_path(@post) %> |
<%= link_to 'Back', posts_path %>

<h2>Comments</h2>
<div id="comments">
  <%= render :partial => @post.comments %>
</div>

<%= form_for [@post, Comment.new] do |f| %>
  <p>
    <%= f.label :body, "New comment" %><br />
    <%= f.text_area :body %>
  </p>
  <p><%= f.submit "Add comment" %></p>
<% end %>
```

Y una acción en el controlador de comentarios
```ruby
# app/controllers/comments_controller.rb
class CommentsController < ApplicationController
  def create
    permitted = params.require(:comment).permit(:body)
    @post = Post.find(params[:post_id])
    @comment = @post.comments.create!(permitted)
    redirect_to @post
  end
end
```

![Commenting posts](https://raw.githubusercontent.com/rodowi/programa-en-rails/master/wiki/blog-04-comments.jpg)

En Rails 4 se protege la asignación masiva, por lo que recibes el error `ActiveModel::ForbiddenAttributesError` si no defines (whitelist) los params con require y permit. Ver http://edgeapi.rubyonrails.org/classes/ActionController/Parameters.html

Y ahora actualizamos nuestro repo y subimos a heroku

```bash
$ git commit -am "Add initial 15m blog app"
$ wget -O- https://toolbelt.heroku.com/install.sh | sh
$ echo 'PATH="/usr/local/heroku/bin:$PATH"' >> ~/.profile
$ source ~/.profile
$ heroku login
$ heroku create
$ git push heroku master
$ heroku run rake db:setup
$ heroku open
```
