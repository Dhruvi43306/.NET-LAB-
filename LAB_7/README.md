# Lab 7 – Entity Framework Core Database Configuration

## Unique Indexes, Default Values, Check Constraints, and Migrations

---
## 1. Aim

To configure database constraints using Entity Framework Core Fluent API in the CourseHub application and maintain data integrity by applying unique indexes, composite unique indexes, default values, and check constraints.

To create and apply EF Core migrations so that the configured database rules are reflected in the SQL Server database.

## 2. Objectives

1. Understand and apply database constraints.
2. Configure unique indexes, composite unique index on entity properties.
3. Configure default values, SQL-based default values for database columns.
4. Understanding the role of `DbContext` and `OnModelCreating()`.
5. Create and apply Entity Framework Core migrations.

### Packages Required

Install the packages if they are not already installed in your project.
| Package | Purpose |
|---|---|
| `Microsoft.EntityFrameworkCore` | Provides the main EF Core functionality. |
| `Microsoft.EntityFrameworkCore.SqlServer` | Provides SQL Server database support. |
| `Microsoft.EntityFrameworkCore.Tools` | Provides Package Manager Console migration commands. |
| `Microsoft.EntityFrameworkCore.Design` | Provides design-time functionality used by EF Core tools. |

## 3. Introduction to Database Constraints

Database constraints are rules applied to database tables to control what type of data can be stored and what conditions the stored data must satisfy.

## 3.1. Why Do We Need Database Constraints?

Imagine a database without constraints. For ex. Suppose a college application stores user information. The following records are inserted:

| UserId | FullName | Email |
|---|---|---|
| 1 | Rahul | rahul@gmail.com |
| 2 | Priya | priya@gmail.com |
| 3 | Amit | rahul@gmail.com |

- Here, two users have the same email address.
- We know that to identify every user, we need to have a different email.
- Here in this example, it creates a data-integrity problem.
- Without a database rule, the database may accept the duplicate.
- With a unique key rule, the database rejects the duplicate.
---

```mermaid
flowchart TD
    App[C# Application Code] -->|SaveChanges| EF[EF Core Model & Migrations]
    DirectSQL[Direct SQL / External Services] --> DB[(Database)]
    
    EF -->|Generates DDL| DB
    
    subgraph DB [Database Layer Constraints]
        PK[Primary Key: Uniqueness & Identity]
        FK[Foreign Key: Referential Integrity]
        UQ[Unique Index: No Duplicate Business Keys]
        CK[Check Constraint: Value/Range Validation]
        NN[Required / Not Null: Mandatory Fields]
    end
    
    DB -->|Rejects Invalid Data| Err[DbUpdateException / SQL Error]
```


---
### Common EF Core Constraints & Configuration

| Constraint Type | Purpose | Fluent API Example |
| --- | --- | --- |
| *Primary Key* | Uniquely identifies each row; never null. | modelBuilder.Entity<User>().HasKey(u => u.Id); |
| *Foreign Key* | Links tables and prevents orphaned child rows. | entity.HasOne(o => o.User).WithMany(u => u.Orders).HasForeignKey(o => o.UserId); |
| *Unique* | Prevents duplicate values in non-PK columns. | entity.HasIndex(u => u.Email).IsUnique(); |
| *Not Null* | Ensures mandatory fields always contain data. | entity.Property(u => u.Username).IsRequired(); |
| *Check* | Enforces custom SQL boolean expressions. | entity.ToTable(t => t.HasCheckConstraint("CK_Price", "[Price] >= 0")); |
---


## 2. Project Files Used in This Lab

The relevant files will usually be arranged like this:

```text
CourseHub/
├── Data/
│   └── CourseHubDbContext.cs
├── Models/
│   ├── Role.cs
│   ├── User.cs
│   ├── Course.cs
│   ├── Assignment.cs
│   └── Submission.cs
├── Migrations/
├── appsettings.json
└── Program.cs
```

Your actual folder names may be different. The main file for this lab is `CourseHubDbContext.cs`, because EF Core model rules are configured in its `OnModelCreating()` method.

---
## 1.3  C# Code

- Open the existing `CourseHubDbContext.cs` file. 
- Inside the existing `OnModelCreating(ModelBuilder modelBuilder)` method, add the following configuration.
- Keep your existing DbSets, relationships, primary keys, and other Lab 6 configuration.

```csharp
using Microsoft.EntityFrameworkCore;
//Declares the database context class for the CourseHub application.
public class CourseHubDbContext : DbContext
{
    //Receives the database configuration options and passes them to the parent `DbContext` class.
    //EF Core uses these options to know which database provider and connection configuration should be used.
    public CourseHubDbContext(
        DbContextOptions<CourseHubDbContext> options)
        : base(options)
    {
    }

    //Overrides the EF Core method that is used to configure the application's database model.
    //We place Fluent API rules here when we want to configure indexes, defaults, relationships, and constraints.
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Calls the implementation of `OnModelCreating()` from the base class.
        // It preserves any model configuration provided by the base context. It is a standard practice when overriding this method.
        base.OnModelCreating(modelBuilder);

        // Unique index on RoleName
        modelBuilder.Entity<Role>()
            .HasIndex(x => x.RoleName)
            .IsUnique();

        // Default value for IsActive
        modelBuilder.Entity<User>()
            .Property(x => x.IsActive)
            .HasDefaultValue(true);

        // Default value for MaxMarks
        modelBuilder.Entity<Assignment>()
            .Property(x => x.MaxMarks)
            .HasDefaultValue(100);

        // Check constraint: Credits must be between 1 and 6
        modelBuilder.Entity<Course>()
            .ToTable(table => table.HasCheckConstraint(
                "CK_Courses_Credits",
                "[Credits] BETWEEN 1 AND 6"));

        // Check constraint: Status must be either Submitted, Graded, Late
        modelBuilder.Entity<Submission>()
            .ToTable(table => table.HasCheckConstraint(
                "CK_Submissions_Status",
                "[Status] IN ('Submitted', 'Graded', 'Late')"));
               
}
```
---
## Migrations

### What Is a Migration?

- A migration is a versioned record of changes to the EF Core data model. 
- EF Core generates migration code that describes how the database schema should be created or changed.

In Visual Studio:

1. Select **Tools** from the menu.
2. Select **NuGet Package Manager**.
3. Select **Package Manager Console**.

Run the following EF Core commands in Package Manager Console to create the migration file and apply the changes to the database:

```powershell
//Command: Add-Miagration [MigrationName]
Add-Migration InitialCreate
Update-Database
```

Follow your instructor's required migration naming if the lab environment already contains an earlier migration.

## .NET CLI Alternative

If you are not using Visual Studio's Package Manager Console, the equivalent .NET CLI commands are:

```bash
dotnet build
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Use either the Package Manager Console commands or the .NET CLI commands. You do not need to run both sets.

---

# 7. Important Concepts for Lab 7

| Concept | Meaning |
|---|---|
| Index | A database structure that helps locate records efficiently. |
| Unique index | An index that also prevents duplicate indexed values. |
| Composite index | An index containing more than one column. |
| Default value | A value the database supplies when an insert omits the column or requests `DEFAULT`. |
| Check constraint | A database rule that validates values during inserts and updates. |
| DbContext | EF Core class that represents a session with the database. |
| ModelBuilder | EF Core API used to configure entities and database rules. |
| Migration | A versioned set of schema changes generated from the EF Core model. |
| `Up()` | Migration method that applies the schema changes. |
| `Down()` | Migration method that reverses the schema changes. |
| `Update-Database` | Package Manager Console command that applies pending migrations. |

---

**End of Lab 7**
