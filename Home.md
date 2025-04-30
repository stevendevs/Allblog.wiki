## 76. Introduction to Section 4: Tables, migrations and naming conventions

Hello and welcome to Section four of the complete Ruby on Rails Developer course.

I hope you're enjoying the course so far.

In this section we will start working on the back end our database and model layers of our Alpha blog

application to begin with.

So far we've only had a couple of pages that we've added to the Alpha blog application, but toward

the end of the last section, we took a brief look at what an entire articles resource would look like

by using a scaffold generator to create the resource itself.

But in our test application now in our Alpha blog, we're going to build these basically the entire

articles resource from scratch so we understand all the code that goes into it.

Okay.

And we're going to start off with the articles table and article model.

But before we do that, let's take a quick look at what the expectations are for the entire resource

and also an idea of Rails naming conventions.

The resource will have an `article model`, an `articles table`, an `articles controller` and also `views`

that allow us to perform all the Crud actions from the front end.

To start, we will focus on 

## the model and the table



 and as per convention, the model name will be article.

Since we are dealing with or defining the characteristics of each individual article.

So it will be  `article ` singular and by convention, if there is an  article  model, Rails will expect

an  `articles` table plural.

So the table name will be articles.

Since this table will include all the articles that are created using the application.

Now the file name the article model file will be named article dot RB again singular model name in snake

case followed by the dot RB extension for Ruby and within it as per standard class definitions.

In Ruby, the class name will be article with an uppercase A or capitalized.

All class names in Ruby are capitalized like this and follow Camelcase convention.


```
class PagesController  < ApplicationController 

end
```



And that's it for the naming conventions for models and tables.

Now, later on you'll be able to modify the standard conventions or expectations that Rails has if you

want to, by specifying what Rails should look for instead.

However, to start off, we will stick to these conventions since they work beautifully and give us

proper understanding of the system.

So knowing these, the first item will create is the articles table.

As we saw in the previous slide, the name of the table will be `articles` and it will have `ID`, `title`

and `description`.

The ID field will be auto generated and maintained by rails and each row will have a unique ID and since

they are unique, we'll be able to use them to identify each article.

This characteristic makes this ID column the `primary key of` this articles table.

Each article will also have these two attributes, title and description of types string and text.

The expectation is title will be relatively shorter, so type string is good enough.

String has a character limit of 255 characters and text would work for description.

Text has a much higher character limit.

All right.

So with this information, let's go ahead and build the articles table.

And to create a table you'll need to generate a migration file.

So I'm going to switch back to my code editor and my terminal.

Here we are.

I'm in my terminal.

And if I do PWD for print working directory, you'll see that I'm in my test app six folder or test

app six application.

This is where we had left off at the end of the last section.

So I'm going to navigate out of this CD space dot dot.

And then now if I type in LZ, you see I have my Alpha blog in this directory as well, so I'm going

to navigate into my Alpha blog directory, CD Alpha and to autocomplete.

I can hit tab over here, then hit enter.

All right, now I'm in my Alpha blog application directory, so I'm going to start my code editor from

here and I am using Visual Studio code, so I'll use the shortcut code space dot.

All right, here we go.

I'm in the Alpha blog application in Visual Studio Code, but I'm going to go back to my terminal since

what I want to do is generate a migration file.

And to do that, I'm going to say rails space, generate space, migration space, and then create underscore

articles.

```
rails generate migration create_articles
```



So this create, underscore articles that is the name I'm giving to the migration file, and the name

of the migration file needs to be `something we understand later` on and named using `Snakecase`.

So I'm going to hit enter or return.

There you go.

It's generated, you see invoke active record and then it created this migration file in the DB Migrate

folder.

So if I take a look at my application code, I'm going to close out of all of these files.

There is my folder.

There is the migrate folder and there is my migration file.

I'm going to pull it up.

All right.

The first part of the name of the migration file.

You see all these numbers over here?

This is a timestamp.

And Rails will use this to track migration files as they are created.

This is the only reason we actually used a generator to create this file instead of creating it by hand.

The ordering of migration files as we create more of them will be very important.

Okay, so because of the way we named our migration file Create articles, Rails was smart enough to

know that we wanted to create an articles table.

So within this define change method that we have, it has the code necessary to create the articles

table pre filled in, but it has no details within this code block.

So what we'll do is we're going to go ahead and add our title attribute within this code.

Block So we're going to say t dot, and we know it's going to be of type string, so t dot string space

and then the attribute name and we're calling it title.

All right.

And normally what I would do is say t dot text and put in description over here as well.

But I want to show you something with that later on.
```
class CreateArticles < ActiveRecord::Migration[8.0]
  def change
    create_table :articles do |t|
t.string :title
      t.timestamps
    end
  end
end


```
So I'm going to leave this out for now.

I'll save the file command s And now what I'm going to do is run this migration file.

And it's important to remember that Rails will only run migration files that have not been run already.

Since this is a new migration file and we haven't run it, I can use the Rails DB Migrate command that

we used toward the end of last section.

So what I'll do here to run the migration file in order to create the table, I'll say Rails space,

DB colon migrate and then hit enter or return.

```
rails db:migrate
```


And you can see that it created the articles table right there.

Okay.

Now I can check out the details of the table in my schema file.

So under the DB folder, you'll see there is this schema dot file that just got generated.

So I'm going to open this up and you see within it I have this articles table and it has the attribute

title of type string.

```
  create_table "articles", force: :cascade do |t|
    t.string "title"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end
```


Now this migration file has already been run by Rails.

As soon as I said Rails DB Migrate.

Basically any time I issue this command, it runs any UNrun migration files or any new migration files

since the last time I issued this command.

So if at this time, if I run rails DB migrate again.


```
rails db:migrate
```
 

You see, nothing happens because there was nothing new or no new migration files to run.

The one that exists has already been run.



Okay, so at this point, even if I wanted to change something in this migration file, for example,

let's say I wanted to update the articles table that was created and have the description field added

as well.

I could be tempted to think that I can go into this migration file, add the field name like this,

I can say t dot text and then say description.

Over here.

```
class CreateArticles < ActiveRecord::Migration[8.0]
  def change
    create_table :articles do |t|
t.string :title
t.text :description 
      t.timestamps
    end
  end
end



If I save it, I could be tempted to think that if I ran Rails DB migrate again, that that change would

have been affected.

So if I do that.

```
rails db:migrate
```
 

You see, nothing happened.

And if I check the schema file, I'll close the one that was open.

I'll go back here into my schema file.

You see that No change took place in the articles table.

It still only has one attribute which is title.

So in this scenario, if I wanted to impact the table in this way by updating an existing or the prior

migration file, what I would have to do is do a rollback of the prior migration that ran and then rerun

rails, DB Migrate again.

And this is not the preferred way to do this, but I'll show you how to do it anyway, since I only

ran one migration and the prior migration was the creation of this table, in order to roll back this

migration, the command to use would be rails db colon rollback and this will roll back or undo the

last migration that ran.

So let's run it.



```
rails db:rollback 

```
 

Check it out.

It has reverted the creation of the articles table.

And what that means is that the articles table is gone.

And if I open up my schema file, you see that no articles table exists.

So since we have rolled back the last migration, while we can do is rerun this migration file which

is now in a not run state, and then this change that we had made would be impacted.


```
class CreateArticles < ActiveRecord::Migration[8.0]
  def change
    create_table :articles do |t|
t.string :title
t.text :description 
      t.timestamps
    end
  end
end
```

So let's try it over here.

We're now going to say Rails, DB, Colon Migrate, and what this will do is run this migration file

all over again.

So hit, enter or return.

And there you go.

```
rails db:migrate

```

It created the articles table.

And if I look at the schema file, you see now I have an articles table with the attributes of title

and description.

Great.

But remember earlier I said that this wasn't the preferred way of doing this.

And there are a few reasons.

And one of them is you are likely to work with multiple people or team members on projects and you will

be sharing code repositories and migration files will be run on their code that they're running in their

machine.

If now another team member working on the project through the code repository downloads the latest changes

to the code that have been made and let's say it includes an update like this where you went to a prior

migration and change something when they run the new code.

That change in the migration file will not be reflected in their database because that migration file

would have already run in their system.

So the code bases will then be out of sync.

And that's just one of the reasons you don't want to do it this way.

So what you want to do instead is always create a new migration file to impact any changes to the database.

So when the team member goes to download the new code, they'll have any new changes reflected in a

new migration file.

So when they run rails db migrate in their system, it'll reflect the new change to the DB Instead of

ignoring an earlier version of a migration file which was updated as in this first case.

So let's see how to do that.

And what we're going to do is we want to add timestamps fields to this articles table.

You see, right now we only have title description.

