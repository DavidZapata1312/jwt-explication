# 🛡️ Autenticación con Passport, JWT y Refresh Tokens

## 📘 1. ¿Qué es Passport?

**Passport** es un *middleware de autenticación* para **Node.js**, diseñado para manejar la lógica de login de forma modular y segura.  
Funciona mediante **estrategias** (strategies), cada una dedicada a un tipo de autenticación: local, JWT, Google, GitHub, etc.

### 🧩 En resumen:
- En **Express**, se usa directamente con `passport` y estrategias como `passport-jwt`.
- En **NestJS**, se integra con `@nestjs/passport`, simplificando el uso con decoradores y guards.

---

## 🔑 2. Passport + JWT

**JWT (JSON Web Token)** es un estándar para transmitir datos firmados entre cliente y servidor.

Cuando se combina con Passport:
1. El usuario inicia sesión.
2. El backend valida sus credenciales.
3. Se genera un **JWT (Access Token)** firmado con una clave secreta (`JWT_SECRET`).
4. En cada petición protegida, el cliente envía el token en el header:
   ```
   Authorization: Bearer <token>
   ```
5. Passport (a través de la **JwtStrategy**) valida la firma y adjunta el payload del usuario al request.

---

## ⚙️ 3. Ejemplo de uso en NestJS

**Estructura típica:**
```
src/
  auth/
    ├── auth.module.ts
    ├── auth.service.ts
    ├── auth.controller.ts
    ├── strategies/
    │     ├── jwt.strategy.ts
    │     └── local.strategy.ts
    └── guards/
          ├── jwt-auth.guard.ts
          └── local-auth.guard.ts
```

**JwtStrategy:**
```typescript
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor() {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: process.env.JWT_SECRET, // 🔐 Firma secreta
    });
  }

  async validate(payload: any) {
    // Datos del token disponibles en el request
    return { userId: payload.sub, username: payload.username };
  }
}
```

**Guard para proteger rutas:**
```typescript
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

**Uso en controlador:**
```typescript
@UseGuards(JwtAuthGuard)
@Get('profile')
getProfile(@Request() req) {
  return req.user; // Información del usuario autenticado
}
```

---

## 🧠 4. Expiración y Refresh Tokens

El **Access Token** (JWT principal) suele tener una vida útil corta (15 minutos aprox).  
Cuando expira, el usuario no debería tener que iniciar sesión de nuevo; para eso existe el **Refresh Token**.

### 🔁 Flujo:
1. El backend genera **dos tokens** al iniciar sesión:
    - `access_token` → dura poco tiempo (ej. 15 min)
    - `refresh_token` → dura más (ej. 7 días)
2. Cuando el access token expira, el cliente envía el refresh token al endpoint `/auth/refresh`.
3. El backend:
    - Verifica el refresh token.
    - Si es válido, **genera un nuevo access token** sin pedir credenciales nuevamente.

---

## 🧱 5. Almacenamiento seguro del Refresh Token

### 🔒 En el backend:
Guardar el **hash** del refresh token (no el token plano) en la base de datos.

```typescript
import * as bcrypt from 'bcrypt';

async storeRefreshToken(user, refreshToken: string) {
  const hashed = await bcrypt.hash(refreshToken, 10);
  user.refreshToken = hashed;
  await this.userRepository.save(user);
}
```

Cuando se recibe un refresh token:
```typescript
async validateRefreshToken(user, token: string) {
  return bcrypt.compare(token, user.refreshToken);
}
```

### 🍪 En el frontend:
- ✅ Guardar en **cookie HTTP-only** (inaccesible por JavaScript).
- ❌ No usar `localStorage` ni `sessionStorage` (vulnerable a XSS).

---

## 🚀 6. Ejemplo del endpoint de refresh

```typescript
@Post('refresh')
async refresh(@Req() req) {
  const refreshToken = req.cookies['refresh_token'];
  return this.authService.refreshTokens(refreshToken);
}
```

Y en el servicio:
```typescript
async refreshTokens(refreshToken: string) {
  const payload = this.jwtService.verify(refreshToken, {
    secret: process.env.JWT_REFRESH_SECRET,
  });

  const user = await this.userRepository.findOne({ id: payload.sub });
  if (!user || !(await this.validateRefreshToken(user, refreshToken))) {
    throw new UnauthorizedException();
  }

  const newAccessToken = this.jwtService.sign({ sub: user.id, username: user.username });
  return { access_token: newAccessToken };
}
```

---

## 🔐 7. Resumen visual

```
+-----------+                     +--------------------+
|  CLIENTE  |                     |     SERVIDOR       |
+-----------+                     +--------------------+
      |        Login (credenciales)       |
      |---------------------------------->|
      |         Access + Refresh Token    |
      |<----------------------------------|
      |------ Authorization: Bearer ------> (Passport JWT valida)
      |                                   |
      |--- Refresh Token (/auth/refresh)->|
      |<---- Nuevo Access Token ----------|
```

---

## ⚖️ 8. Comparativa: Express vs NestJS

| Aspecto | Express + Passport | NestJS + Passport |
|----------|-------------------|-------------------|
| Configuración | Manual con `passport.use()` | Automática con `@nestjs/passport` |
| Inyección de dependencias | Global, imperativa | Modular, basada en DI |
| Guards y Decoradores | No incluidos | `@UseGuards()`, `@Request()`, `@Controller()` |
| Organización | Más libre | Estructura modular por defecto |
| Escalabilidad | Requiere organización manual | Altamente escalable |

---

## 🧩 9. Variables de entorno recomendadas

```env
# .env
JWT_SECRET=mi_clave_ultrasecreta
JWT_EXPIRES_IN=900s
JWT_REFRESH_SECRET=mi_clave_de_refresh
JWT_REFRESH_EXPIRES_IN=7d
```

---

## 🧾 10. Conclusión

- **Passport** simplifica la autenticación con estrategias listas para usar.
- **JWT** maneja sesiones sin estado, ideal para APIs modernas.
- **Refresh Tokens** permiten sesiones largas sin comprometer seguridad.
- En **NestJS**, todo esto se integra de forma modular y clara mediante `@nestjs/passport`, `JwtStrategy`, `AuthGuard` y `JwtService`.

---

> 💡 **Siguiente paso:**  
> Implementar un ejemplo práctico en el repositorio `jwt-class` comparando:
> - Autenticación JWT con **Express + Passport**
> - Autenticación JWT con **NestJS + Passport**