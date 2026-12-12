FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# copie juste le csproj avant pour que le restore reste en cache
COPY src/API_Produits/API_Produits.csproj src/API_Produits/
RUN dotnet restore src/API_Produits/API_Produits.csproj

COPY src/ src/
RUN dotnet publish src/API_Produits/API_Produits.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
EXPOSE 8080
ENTRYPOINT ["dotnet", "API_Produits.dll"]