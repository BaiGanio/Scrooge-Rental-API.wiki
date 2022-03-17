- Seeding & manipulating initial data is achieved by uncommented two lines in `Program.cs`
  - `builder.Services.AddDbContext<AppDbCtx>(opt => opt.UseSqlServer(configuration.GetConnectionString("dbconn")));`
  - `PrepDb.PopulateDb(app);`
  - also can change the pre-populated collections in `PrepDb.cs` by own preferences

- Upon `API` folder run:
  - `update-database` - this will create the db schema