# Etapa 1: Compilar frontend
FROM node:24-alpine AS build-frontend
WORKDIR /usr/app
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

# Etapa 2: Compilar backend
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build-backend
WORKDIR /app
COPY backend/MangaApi.csproj ./
RUN dotnet restore
COPY backend/ ./
RUN dotnet publish -c Release -o out

# Etapa 3: Imagen final (ASP.NET runtime)
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build-backend /app/out ./
COPY --from=build-frontend /usr/app/dist ./wwwroot
CMD ["dotnet", "MangaApi.dll"]
