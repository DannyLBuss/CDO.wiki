## How to restart the server locally after a few days off programming #

Step 1. locate the database within your personal Sites folder
Step 2. activate your virtual environment 
Step 3. run the server

```
cd /Users/daniellebuss/Sites/demography_database
source venv/bin/activate
python manage.py runserver
```

The server is now ready to be opened locally in the web browser using the address given out by the terminal 

##How to update the migration scripts or database after changes have been made to key files, for example models.py or manage.py #

```
python manage.py upgrade
```

##How to deal with the following migration error code..... #

```
OperationalError: (OperationalError) (1045, "Access denied for user 'root'@'localhost' (using password: YES)") None None
```

##How to deal with the following super long migration error code that involves dropping fields by hand in PHPmyAdmin..... #

```
File "migrations/versions/2412e0dda955_.py", line 61, in upgrade
    op.drop_column('publications', 'purposes_id')
raise errorclass, errorvalue
sqlalchemy.exc.OperationalError: (OperationalError) (1553, "Cannot drop index 'purposes_id': needed in a foreign key constraint") 'ALTER TABLE publications DROP COLUMN purposes_id' ()
INFO  [alembic.migration] Running upgrade 415de1388b0b -> 2412e0dda955, empty message
```

To understand what this means, you need to first grasp the concept of what a foreign key is. Here is the definition: 

In the context of relational databases, a foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table or the same table. In simpler words, the foreign key is defined in a second table, but it refers to the primary key in the first table.

In our database a foreign key is identified by the name of the field with an _id afterwards. In the example here, the foreign key causing the error is purposes_id. For info, this relates to the purposes meta-table, which is a table made up of 8 purposes (boolean fields) that relate to what the original purpose of the paper was, for example, comparative demography (publication_purposes_comparative_demography) or PVA - population viability analysis (publication_purposes_pva). 

Dealing with the error: 

1. Find the foreign key it relates too, there can be more than one, these will always have the _id after. In the example above, this is purposes_id.
2. Login to your local PHPmyAdmin at the following link (remember to replace username for your own): http://localhost/~yourusername/phpmyadmin/
3. Delete the foreign Key manually in PhPmyAdmin. 
           * Go to: demog_compadre (on the left handside)
           * Then on the bar at the top, click on structure
           * Then click relation view which will bring up any foreign key constraints
           * Remove any associated with the error by clicking drop. Leave the others alone.
Note: Foreign key names are generated automatically and once an edit is made to the original text file/ meta-table they will try to be re-generated. However, this causes an error and they need to be dropped so when the migration script is run they will be re-generated without this collision. This is a slightly tedious fault with the database structure we currently use. 

4. Find the previous migrated version in the database using a text editor. You can see from the error above, the previous version "415de1388b0b" is being converted to the new version "2412e0dda955", when the error occurred. 
5. Once you have found the version you will need to delete a large chunk of text from the migration file, example:
6. Once you have deleted the text, type 

```
PASS
```

in it's place.  

##How to add a new field to the database and API #

##How to remove an existing field that is no longer relevant #

##How to query the database from the terminal #

It is nice to be able to understand the structure of the database, especially if you are unfamiliar to COMPADRE or/and programming, I am going to run you through some basic queries to help you get the hang of things. 

To do this first we need to close the server (CTRL + C) and open the python shell in terminal

```
python manage.py shell
```

###How many matrices do we currently have in the database? #

```
Matrix.query.count()
```

###Which matrices are available for the following species "Astragalus_alopecurus"#

The matrices are within the matrix model, whilst the species names are within the population model, here we need to join them together.

```
Matrix.query.join(Population).filter(Population.species_author=="Astragalus_alopecurus").all()
```

###Print the matrix no. that have a matrix start year after 2010#

```
Matrix.query.filter(Matrix.matrix_start_year > 2010).all()
```

###Print the rows that have a matrix start year more than 2014 in descending order (currently not working) #

```
Matrix.query.filter(Matrix.start_year > 2014).order_by(desc(Matrix.start_year).all()
```

```
Matrix.query.join(Matrix.population).join(Population.species).join(Species.taxonomies).filter(Taxonomy.species_author == "Astragalus_alopecurus").all()
```

##To exit the Python Shell press CTRL + D in terminal #