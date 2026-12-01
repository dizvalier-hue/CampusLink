FROM ://microsoft.com AS build
WORKDIR /src

# Copy csproj from the inner CampusLink folder and restore
COPY ["CampusLink/CampusLink.csproj", "CampusLink/"]
RUN dotnet restore "CampusLink/CampusLink.csproj"

# Copy everything else and publish
COPY . .
RUN dotnet publish "CampusLink/CampusLink.csproj" -c Release -o /app/publish

FROM ://microsoft.com AS final
WORKDIR /app
COPY --from=build /app/publish .

ENV ASPNETCORE_URLS=http://+:${PORT:-8080}
EXPOSE 8080

ENTRYPOINT ["dotnet", "CampusLink.dll"]
