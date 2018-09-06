## Basic
`gem install rails`
`rails new nomProjet`
`rails server`
`ruby bin/rails server`

`rails g controller`
`rails g model`
`rails g scaffold Nom col:string col:text col:integer`

## Migration
`rails g migration nomTable col:string col:text col:integer`
`rails db:migrate`
`rails db:rollback`

## Fichiers migrations
t.rename :old,:new
t.timestamps

change_table
create_table

## Formats de rendu
      respond_to do |format|
        format.html
        format.json { render json: @posts} # Rendre en JSON nos élements @posts
        # format.json { render json: @posts.as_json(only:[:name, :created_at])} # Rendre en JSON nos élements @posts
        format.xml { render xml: @posts} # Rendre en XML
      end 

