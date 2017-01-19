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

##How to deal with the following migration error code..... #

```
INFO  [alembic.migration] Running upgrade 1abf11aab6cd -> 415de1388b0b, empty message
```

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