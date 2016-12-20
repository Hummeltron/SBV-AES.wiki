!Warning!
Basic Python and advanced SQL knowledge required

Any DB architecture can be converted into any other with the same or less data.
If you're looking to convert to a more optimized model this is the place.

In our project, we converted  from a highly unoptimized database to a nicely scaling powerhouse in sqlite3, following a few steps and writing a python script to execute them.

We've had a lucky case with our conversion, because relation tables were used at any possible occasion. These indexed all the IDs of tables, leaving us with just a simple comparison to draw for a successful conversion.

This though is directed at generalizing migrations and having a useful one for _any integrity and any structure_.



