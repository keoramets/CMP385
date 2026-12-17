# CMP385 | Paper review portal

An ASP.NET Core Razor Pages coursework prototype for managing papers, authors and reviewers. It separates the administrator’s view of submissions from the reviewer’s report.

## Explore the workflow

- [Login](Pages/login.cshtml) is the entry page. Registration is available from the shared navigation.
- [Admin](Pages/admin.cshtml) groups paper, author and reviewer management.
- [Reviewer report](Pages/reviewer-report.cshtml) shows how a review is presented.

## Run locally

Install the .NET 8 SDK, then run `dotnet run --project CMP385.csproj`. Open the address printed in the terminal.

[Program.cs](Program.cs) configures Razor Pages and static files. The [shared layout](Pages/Shared/_Layout.cshtml) provides navigation. Treat the account screens as coursework and use sample data.
