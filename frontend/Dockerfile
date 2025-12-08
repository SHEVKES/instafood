# שלב build: בונה את אפליקציית ה-React
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# שלב ריצה: מגישים את ה-build דרך nginx
FROM nginx:alpine

# מוחקים קובץ קונפיג ברירת מחדל
RUN rm /etc/nginx/conf.d/default.conf

# מעתיקים את הקונפיג שלנו
COPY nginx.conf /etc/nginx/conf.d/default.conf

# מעתיקים את ה-build של React
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
