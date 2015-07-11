You can find nightly builds of the EF7 code base hosted on (MyGet)[https://www.myget.org/F/aspnetvnext/] but beware that the code base is rapidly changing.

You can find CI builds of the SQL Server Compact provider code base hosted on (MyGet)[https://www.myget.org/F/ef7-sqlce/] - CI builds mean that each Merge to the Master branch with passing tests will be published to the MyGet feed.

Configure the NuGet Package Manager in Visual Studio 2015 to point to the three feeds below. Or add a file called Nuget.config to your solution folder:

```
    <?xml version="1.0" encoding="utf-8"?>
    <configuration>
       <packageSources>
          <add key="AspNetVNext" value="https://www.myget.org/F/aspnetvnext/api/v2" />
          <add key="SqlCe" value="https://www.myget.org/F/ef7-sqlce/api/v2" />
          <add key="NuGet" value="https://api.nuget.org/v3/index.json" />
       </packageSources>
    </configuration>
```
## You need Visual Studio 2015 RC or later
The EF7 NuGet packages use some new metadata that is only supported in NuGet 3.0 or higher. (Support for VS 2013 under consideration/investigation)

## You need NuGet 3.0 RC2 or later (for VS 2015 RC)
Download and install from (here)[https://nuget.codeplex.com/releases/view/615507]

## Install the Entity Framework 7 SQL Server Compact provider
To get the SQL Server Compact EF7 provider in your project you need to install the package for the SQL Server Compact provider. 

Run the following command in Package Manager Console to install the SQL Server Compact 4.0 provider. 

```
Install-Package EntityFramework7.SqlServerCompact40 –Pre
```
If you want to use SQL Server Compact 3.5 SP2, then run:

```
Install-Package EntityFramework7.SqlServerCompact35 –Pre
```

## Create Your Model
Define a context and classes that make up your model. Note the new **OnConfiguring** method that is used to specify the data store provider to use (and, optionally, other configuration too).

```csharp
using System;
using System.Collections.Generic;
using Microsoft.Data.Entity;

namespace Sample
{
    public class BloggingContext : DbContext
    {
        public DbSet<Blog> Blogs { get; set; }
        public DbSet<Post> Posts { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlCe(@"Data Source=C:\data\Blogging.sdf");
        }

        protected override void OnModelCreating(ModelBuilder builder)
        {
            builder.Entity<Blog>()
                .Collection(b => b.Posts)
                .InverseReference(p => p.Blog)
                .ForeignKey(p => p.BlogId);
        }
    }

    public class Blog
    {
        public int BlogId { get; set; }
        public string Url { get; set; }

        public List<Post> Posts { get; set; }
    }

    public class Post
    {
        public int PostId { get; set; }
        public string Title { get; set; }
        public string Content { get; set; }

        public int BlogId { get; set; }
        public Blog Blog { get; set; }
    }
}
```

## Create Your Database
Now that you have a model, you can use migrations to create a database for you.

In Package Manager Console (**Tools –> NuGet Package Manager –> Package Manager Console**):

1. ```Install-Package EntityFramework.Commands -Pre -Version 7.0.0-beta6-13586
``` to make the migrations commands available in your project.
* ```Add-Migration MyFirstMigration``` to scaffold a migration to create the initial set of tables for your model.
* ```Apply-Migration``` to apply the new migration to the database. Because your database doesn't exist yet, it will be created for you before the migration is applied.

If you make future changes to your model, you can use the ```Add-Migration``` command to scaffold a new migration to apply the corresponding changes to the database. Once you have checked the scaffolded code (and made any required changes), you can use the ```Apply-Migration``` command to apply the changes to the database.

## Create a Model from an existing database
If you already have a database, your can use the Package Manager Console Reverse-Engineer command to create your model classes from an existing database. To do this, you must add a couple of NuGet packages to your project:

```
Install-Package EntityFramework.Commands -Pre
Install-Package EntityFramework7.SqlServerCompact40.Design -Pre
```
You can now generate DbContext and POCO classes from your existing database:

```
Reverse-Engineer -ConnectionString "Data Source=C:\data\Blogging.sdf" -Provider 
EntityFramework7.SqlServerCompact40
```

## Use Your Model
You can now use your model to perform data access.

```csharp
using System;

namespace Sample
{
    class Program
    {
        static void Main(string[] args)
        {
            using (var db = new BloggingContext())
            {
                db.Blogs.Add(new Blog { Url = "http://erikej.blogspot.com" });
                db.SaveChanges();

                foreach (var blog in db.Blogs)
                {
                    Console.WriteLine(blog.Url);
                }
                Console.ReadKey();
            }
        }
    }
}
```