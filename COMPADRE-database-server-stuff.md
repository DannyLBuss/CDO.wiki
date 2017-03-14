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

##How to update the migration scripts or database after changes have been made to key files, for example models.py or manage.py (new) #

1. log into PhP my admin and drop the database (demog_compadre)
2. create a new database called demog_compadre - utf-8 general ci
3. on the terminal access your sites database folder:

```cd /Users/enterUsername/Sites/demography_database```

4. load the virtual environment:

```source venv/bin/activate```

5. remove the migrations folder (!!MAC only, google correct code for windows!!):

```rm -r migrations```

6. check you have all the current requirements:

```pip install -r requirements/common.txt```

7. use the deploy command to migrate the database:

```python manage.py deploy```

8. add the data: 

```python manage.py migrate_all```


##How to update the migration scripts or database after changes have been made to key files, for example models.py or manage.py (old) #

```
python manage.py upgrade
```

##How to deal with the following migration error code..... #

```
OperationalError: (OperationalError) (1045, "Access denied for user 'root'@'localhost' (using password: YES)") None None
```

This error comes about when multiple users are locally contributing to the project and running a mirror on each of their local servers. This means passwords are different depending on what system you are running from and who the collaborative user is. Therefore it is a simple fix, as you just need to enter your personal password into the config.py text file. 

* Open the config.py text file     ~/Sites/demography_database/config.py 
* Find the following syntax and enter your mysql password that you set up when you installed mysql on your system where I have typed enterpasswordhere..... leave the @localhost etc. 

```
class DevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = os.environ.get('DEV_DATABASE_URL') or \
        'mysql://root:enterpasswordhere@localhost/demog_compadre'
``` 

* Save the file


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

4. Next,find the previous migrated version in the database using a text editor. You can see from the error above, the previous version "415de1388b0b" is being converted to the new version "2412e0dda955", when the error occurred. This will be under demography_database/migrations/versions.  
5. Once you have found the version you will need to delete a large chunk of text from the version migration file. Delete the text from the upgrade section, it is rather long, example:
```
def upgrade():
    ### commands auto generated by Alembic - please adjust! ###
    op.create_table('spand_ex_growth_types',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('type_name', sa.String(length=64), nullable=True),
    sa.Column('type_description', sa.Text(), nullable=True),
    sa.PrimaryKeyConstraint('id')
    )
```
6. Once you have deleted the text, type 

```
pass
```

in it's place. The upgrade part of the file should now look like this: 

```
def upgrade():
    ### commands auto generated by Alembic - please adjust! ###
    pass
    ### end Alembic commands ###
```

##How to add a new field to the database and API #

When adding a new field, the field needs to be added to the following files: models.py; manage.py

1. Open the models.py text file     ~/Sites/demography_database/app/user_guide/models.py
2. Locate the parent model of the field you are adding. In this example, I am adding the boolean (TRUE/FALSE) field of invasive status for each species. Species is therefore the parent model and the field in the csv is called species_gisd_status. Each parent model follows the word class so I can search for "class Species". The correct part of the file will look like this: 

```
class Species(db.Model):
    query_class = VersionQuery
    __tablename__ = 'species'
    id = db.Column(db.Integer, primary_key=True)
    species_accepted = db.Column(db.String(64))
    species_common = db.Column(db.String(200))
```

To add my field I would type this: 

```
species_gisd_status = db.Column(db.Boolean())
```

My Species parent model example would now contain 3 fields, species_accepted, species_common and species_gisd_status and look like this: 

```
class Species(db.Model):
    query_class = VersionQuery
    __tablename__ = 'species'
    id = db.Column(db.Integer, primary_key=True)
    species_accepted = db.Column(db.String(64))
    species_gisd_status = db.Column(db.Boolean())
    species_common = db.Column(db.String(200))
```

For information, species_accepted and species_common are both string fields with character limits. Here, species_common can only be up to 200 characters, whilst species_accepted can be up to 64. I have highlighted some different types of data types using examples from fields in our database in the section below. 

3. add to the JSON for the API this can also be located within the parent model found in models.py 

If you scroll down slightly within the Species parent model under class Species, you will find the following syntax: 

```
def to_json(self, key):
        species = {
            'request_url' : url_for('api.get_one_entry', id=self.id, model='species', key=key,
                                      _external=False),
            'data' : {
                'species_accepted': self.species_accepted,
                'taxonomy' : [taxonomy.to_json_simple(key) for taxonomy in self.taxonomies][0],
                'traits' : [trait.to_json_simple(key) for trait in self.traits],
            }
        }
```

Add this within the data part:

```
'species_gisd_status': self.species_gisd_status,
```

It should now look like this: 

```
def to_json(self, key):
        species = {
            'request_url' : url_for('api.get_one_entry', id=self.id, model='species', key=key,
                                      _external=False),
            'data' : {
                'species_accepted': self.species_accepted,
                'species_gisd_status': self.species_gisd_status,
                'taxonomy' : [taxonomy.to_json_simple(key) for taxonomy in self.taxonomies][0],
                'traits' : [trait.to_json_simple(key) for trait in self.traits],
            }
        }
```

The JSON needs completing for each field and also for each model this parent model "Species" is related too. In the example above, the JSON for the relationship between the Species model and the Taxonomy model is represented by: 

```
'taxonomy' : [taxonomy.to_json_simple(key) for taxonomy in self.taxonomies][0],
```

Whilst, the individual field species_accepted is represented by: 

```
'species_accepted': self.species_accepted,
```

4. Next, we need to add this new field "species_gisd_status" to the migration script 

* Open the manage.py text file 
* Locate the @manager.command def submit_new

For info, this function is asking whether the species_accepted already exists or not in the Species model and if it doesn't it is adding the information about this species. 

```
species = Species.query.filter_by(species_accepted=data["species_accepted"]).first()

    if species == None:
        species = Species(species_accepted=data["species_accepted"])        
        species.gbif_taxon_key = data["species_gbif_taxon_key"]
        species.species_iucn_taxonid = data["species_iucn_taxonid"]
        species.species_accepted = data["species_accepted"]       
```

Here, we need to add the boolean field of species_gisd_status, insert: 

```
species.species_gisd_status = 1 if data["species_gisd_status"] else 0
```

The data should now look like this: 

```
species = Species.query.filter_by(species_accepted=data["species_accepted"]).first()

    if species == None:
        species = Species(species_accepted=data["species_accepted"])        
        species.gbif_taxon_key = data["species_gbif_taxon_key"]
        species.species_iucn_taxonid = data["species_iucn_taxonid"]
        species.species_accepted = data["species_accepted"] 
        species.species_gisd_status = 1 if data["species_gisd_status"] else 0
```

As gisd is boolean, it is saying if there is data put 1 and if not put 0 aka TRUE FALSE 

##There are many different data types that each field can take. Here are some examples from our database: #

```
species_accepted = db.Column(db.String(64))
iucn_status_id = db.Column(db.Integer, db.ForeignKey('iucn_status.id'))
gbif_taxon_key = db.Column(db.Integer)
image_path = db.Column(db.Text)
```

##Once you have added or removed a field, re-migrating the original data. #

Once you have added or removed a field, you might want to re-migrate the original data. However, if you just run the migration commands you will append additional rows onto the existing data and will have duplicates. 

1. First you need to drop the old data. To do this login to your local PHPmyAdmin at the following link (remember to replace username for your own): http://localhost/~yourusername/phpmyadmin/

     * click on demog_compadre at the top of the left-hand column 
     * click on operations in the top bar 
     * click on Drop the database (DROP) - this is in red near the right of the screen under "Remove database"

2. Now you need to re-create the database in PhPmyAdmin. 

    * click on the PhPMyAdmin logo on the top left 
    * click on databases
    * under the create database title enter the following name into the database name textbox "demog_compadre"
    * from the collation drop down choose "utf8_general_ci" and then click create database.

3. Now you need to drop the migrations folder from the current database. Type the following command in the command line:

```
rm -r migrations/
```

4. Finally, 

i) re-create the initial migration script and migrations folder 

```
python manage.py db init
```

ii) re-migrate the database from the command line/ terminal

```
python manage.py db migrate
```

iii) upgrade the database to make sure any changes are in place

```
python manage.py db upgrade
```

iv) migrate the meta-tables to update any changes to the meta-tables

```
python manage.py migrate_meta
```

v) a quick check before we migrate the csv (which puts all the data into the database). Check that the csv that you want to migrate matches the one listed in the csv_migrate_new function in the manage.py text file, in the example below we would be migrating a csv called comadre_migration_2017.csv). 

```
#@manager.command
#def csv_migrate_new():
    #import csv
    #input_file = UnicodeDictReader(open("app/compadre/comadre_migration_2017.csv", "rU"))
```

vi) finally, migrate the csv, which puts all the data into the database 👍 

```
python manage.py csv_migrate_new
```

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

###Print the number of matrices that have not yet been released yet for COMADRE 
```
Matrix.query.join(Matrix.population).join(Population).join(Population.database).join(Database).filter(Database.database_master_version=="X").join(Population.species).join(Species).join(Species.taxonomy).join(Taxonomy).filter(Taxonomy.kingdom=="Animalia").count()
```
###Print the number of populations that have not yet been released (assigned a version)

```
Population.query.join(Database).filter(Database.database_master_version=="X").count()
```

###Print the rows that have a matrix start year more than 2014 in descending order (currently not working) #

```
Matrix.query.filter(Matrix.start_year > 2014).order_by(desc(Matrix.start_year).all()
```

```
Matrix.query.join(Matrix.population).join(Population.species).join(Species.taxonomies).filter(Taxonomy.species_author == "Astragalus_alopecurus").all()
```

##To exit the Python Shell press CTRL + D in terminal #