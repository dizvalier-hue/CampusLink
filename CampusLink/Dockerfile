FROM ://microsoft.com AS build
WORKDIR /src

COPY ["CampusLink.csproj", "./"]
RUN dotnet restore "CampusLink.csproj"

COPY . .
RUN dotnet publish "CampusLink.csproj" -c Release -o /app/publish

FROM ://microsoft.com AS final
WORKDIR /app
COPY --from=build /app/publish .

ENV ASPNETCORE_URLS=http://+:${PORT:-8080}
EXPOSE 8080

ENTRYPOINT ["dotnet", "CampusLink.dll"]
