## Info on this page valid from July 29, 2015

## Ensure NuGet 2.8.5 or later is intalled
Installing EF7 requires NuGet 2.8.5 (or higher). Make sure you restart Visual Studio after installing the update.

**Visual Studio 2015** - No updates needed, a compatible version of NuGet is included.

**Visual Studio 2013** [Install the latest NuGet for VS2013](https://visualstudiogallery.msdn.microsoft.com/4ec1526c-4a8c-4a84-b702-b21a8f5293ca) 

**Visual Studio 2010 and 2012** [Install the latest NuGet for VS2012 and 2010](https://visualstudiogallery.msdn.microsoft.com/27077b70-9dad-4c64-adcf-c7cf6bc9970c)

NuGet version numbers can be confusing, while the required release is branded 2.8.5 the product version of the extension is 2.8.60318.xxx.

## Install the Entity Framework 7 SQL Server Compact provider
To get the SQL Server Compact EF7 provider in your project you need to install the package for the SQL Server Compact provider. Your project must target .NET 4.5 or higher.

Run the following command in Package Manager Console to install the SQL Server Compact 4.0 provider. 

```
Install-Package EntityFramework7.SqlServerCompact40 –Pre
```
If you want to use SQL Server Compact 3.5 SP2, make sure the [SQL Server Compact 3.5 SP2 runtime](https://www.microsoft.com/en-us/download/details.aspx?id=5783) is installed, then run:

```
Install-Package EntityFramework7.SqlServerCompact35 –Pre
```

## Create Your Model
Define a context and classes that make up your model. Note the new **OnConfiguring** method that is used to specify the data store provider to use (and, optionally, other configuration too). You can also code generate a model from an existing database, see below.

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

1. ```Install-Package EntityFramework7.Commands -Pre 
``` to make the migrations commands available in your project.
* ```Add-Migration MyFirstMigration``` to scaffold a migration to create the initial set of tables for your model.
* ```Apply-Migration``` to apply the new migration to the database. Because your database doesn't exist yet, it will be created for you before the migration is applied.

If you make future changes to your model, you can use the ```Add-Migration``` command to scaffold a new migration to apply the corresponding changes to the database. Once you have checked the scaffolded code (and made any required changes), you can use the ```Apply-Migration``` command to apply the changes to the database.

## Create a Model from an existing database
If you already have a database, your can use the Package Manager Console Reverse-Engineer command to create your model classes from an existing database. This feature is only available in Visual Studio 2015.

To do this, you must add a couple of NuGet packages to your project:

In Package Manager Console (**Tools –> NuGet Package Manager –> Package Manager Console**):

1. ```Install-Package EntityFramework7.Commands -Pre ``` to make the reverse engineer command available in Package Manager Console.
* ```Install-Package EntityFramework7.SqlServerCompact40.Design -Pre``` to install the SQL Server Compact reverse engineer component.
* ```Reverse-Engineer -ConnectionString "Data Source=C:\data\Blogging.sdf" -Provider 
EntityFramework7.SqlServerCompact40``` to generate DbContext and POCO classes in your project from your existing database.

A reverse engineer component for SQL Server Compact 3.5 SP2 is also available: EntityFramework7.SqlServerCompact35.Design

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