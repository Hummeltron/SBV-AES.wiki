(expecting ruby and the rails gem have been installed)

##  Step 1 : Locate your Project

Open the Command prompt and CD to your project just like in the following example

`cd C:\Users\test\Documents\SBV-AES`

## Step 2 : Create your Database

Rails has the excellent method of _scaffolding_ , creating a model just by typing the following lines

`$ rails generate scaffold <TABLE> <COLUMN:DATATYPE> , <COLUMN:DATATYPE>`

_There is no need to create ID's , as they are automatically generated for the primary keys._

## Step 3 : Migrate your Database

To actually "apply" your Database to the program, you are going to have to migrate it into the 'db' folder.
Use the following command to do so.

`$ rake db:migrate`

