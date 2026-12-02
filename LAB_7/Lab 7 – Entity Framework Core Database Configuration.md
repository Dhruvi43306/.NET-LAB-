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

### 4 Common EF Core Constraints & Configuration

| Constraint Type | Purpose | Fluent API Example |
| --- | --- | --- |
| *Primary Key* | Uniquely identifies each row; never null. | modelBuilder.Entity<User>().HasKey(u => u.Id); |
| *Foreign Key* | Links tables and prevents orphaned child rows. | entity.HasOne(o => o.User).WithMany(u => u.Orders).HasForeignKey(o => o.UserId); |
| *Unique* | Prevents duplicate values in non-PK columns. | entity.HasIndex(u => u.Email).IsUnique(); |
| *Not Null* | Ensures mandatory fields always contain data. | entity.Property(u => u.Username).IsRequired(); |
| *Check* | Enforces custom SQL boolean expressions. | entity.ToTable(t => t.HasCheckConstraint("CK_Price", "[Price] >= 0")); |
---
---
## 5.  C# Code

- Open the existing `CourseHubDbContext.cs` file. 
- Inside the existing `OnModelCreating(ModelBuilder modelBuilder)` method, add the following configuration.
- Keep your existing DbSets, relationships, primary keys, and other Lab 6 configuration.

```csharp
using Microsoft.EntityFrameworkCore;
//Declares the database context class for the CourseHub application.
//DbContext is already provided by EF Core Because EF Core already provides database-related functionality inside DbContext.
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
## 6. Migrations

### What Is a Migration?

- A migration is a versioned record of changes to the EF Core data model. 
- EF Core generates migration code that describes how the database schema should be created or changed.

In Visual Studio:

1. Select **Tools** from the menu.
2. Select **NuGet Package Manager**.
3. Select **Package Manager Console**.

Run the following EF Core commands in Package Manager Console to create the migration file and apply the changes to the database:

```powershell
//Command: Add-Migration [MigrationName]
Add-Migration InitialCreate
Update-Database
```


### 6.1 Up() and Down() Methods in EF Core Migration

Every EF Core migration contains two important methods:

1. **Up() Method:** Applies changes to the database.
2. **Down() Method:** Reverses the changes made by the Up() method.

### Migration Flowchart

```mermaid
flowchart TD
    A["EF Core Migration"] --> B["Up() Method"]
    A --> C["Down() Method"]

    B --> D["Apply Database Changes"]
    D --> E["Create Unique Index"]
    D --> F["Add Column"]
    D --> G["Add Constraint"]

    C --> H["Undo Database Changes"]
    H --> I["Drop Unique Index"]
    H --> J["Remove Column"]
    H --> K["Remove Constraint"]

    style B fill:#d1fae5,stroke:#059669,color:#065f46
    style C fill:#fee2e2,stroke:#dc2626,color:#991b1b
```

### Example: Up() and Down() Execution Flow

```mermaid
flowchart TD
    A["Create Migration"] --> B["UP() Method"]
    B --> C["Apply Changes to Database"]
    C --> D["Unique Index Created"]
    D --> E["Database Updated"]

    E --> F["Rollback Migration"]
    F --> G["DOWN() Method"]
    G --> H["Undo Database Changes"]
    H --> I["Unique Index Removed"]
    I --> J["Previous Database State"]

    style B fill:#d1fae5,stroke:#059669,color:#065f46
    style G fill:#fee2e2,stroke:#dc2626,color:#991b1b
```

### Difference Between Up() and Down()

| Up() Method | Down() Method |
|---|---|
| Applies changes | Reverses changes |
| Creates an index | Drops an index |
| Adds a column | Removes a column |
| Adds a constraint | Removes a constraint |

**Remember:**
- `Up()` = Apply changes.
- `Down()` = Undo changes.

**Note:** EF Core automatically generates both methods when we execute the `Add-Migration` command.


## .NET CLI Alternative

If you are not using Visual Studio's Package Manager Console, the equivalent .NET CLI commands are:

```bash
dotnet build
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Use either the Package Manager Console commands or the .NET CLI commands. You do not need to run both sets.
