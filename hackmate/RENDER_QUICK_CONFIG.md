# ⚡ Render Backend - Quick Configuration

## 🔧 Service Settings

**Language:** `Java`  
**Runtime:** `Java 17`  
**Root Directory:** `backend`  

**Build Command:**
```bash
./mvnw clean package -DskipTests
```

**Start Command:**
```bash
java -Dserver.port=$PORT -jar target/hackmate-backend-0.0.1-SNAPSHOT.jar
```

## 🌍 Environment Variables (Copy & Paste)

### Database (PostgreSQL - Recommended)
```
SPRING_DATASOURCE_URL=postgresql://your-postgres-url-from-render
SPRING_DATASOURCE_USERNAME=your_db_username
SPRING_DATASOURCE_PASSWORD=your_db_password
SPRING_DATASOURCE_DRIVER_CLASS_NAME=org.postgresql.Driver
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SPRING_JPA_SHOW_SQL=false
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.PostgreSQLDialect
```

### JWT & Security
```
JWT_SECRET=your-super-secret-jwt-key-make-it-very-long-and-random-123456789
JWT_EXPIRATION=86400000
```

### Google OAuth2 (Optional)
```
SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_ID=your-google-client-id
SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_SECRET=your-google-client-secret
```

### CORS & Server
```
CORS_ALLOWED_ORIGINS=https://your-frontend-domain.vercel.app,http://localhost:3000
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=production
```

## 📝 Quick Steps

1. **Create Web Service** on Render
2. **Connect GitHub** repository
3. **Set Root Directory** to `backend`
4. **Copy Build & Start commands** from above
5. **Add Environment Variables** from above
6. **Deploy!**

## 🗄️ Database Setup

**For PostgreSQL (Recommended):**
1. Create PostgreSQL database on Render
2. Copy connection URL to `SPRING_DATASOURCE_URL`
3. Add to `pom.xml`:
```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

**Your API URL:** `https://your-service-name.onrender.com`