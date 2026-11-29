# Dlily — Tourism Booking Platform

A tourism booking platform for hotels, attractions and tour guides in Egypt. I built the booking flow, authentication and the real-time chat between tourists and guides.

**Stack:** ASP.NET MVC · C# · Entity Framework Core · SQL Server · WebSockets

## What's in the repo

- `dlily_project/Controllers` — `HotelController`, `AttractionsController`, `TourGuideController`, `CartController`, `AuthController`, `HomeController`
- `dlily_project/DAL` — EF Core `ApplicationDbContext` and models for hotels, offers, attractions, cart items
- Booking flow: browse offers, add to cart, confirm
- Authentication and role-based access for tourists and tour guides
- Real-time chat between tourists and guides over WebSockets

## Running it

1. Open `dlily_project.sln` in Visual Studio.
2. Set the connection string in `appsettings.json` to your SQL Server instance.
3. Apply the EF Core migrations, then run the project.

Built in 2025 as a team project.
