# Carteirinha Universitária Digital

Sistema de carteirinha universitária digital com QR Code para o Centro Universitário La Salle (UniLaSalle).  
Backend: **Spring Boot 3.3.5 + Java 21**. Frontend: **React + TypeScript + Vite** (servido como build estático pelo Spring Boot).

---

## Pré-requisitos

| Ferramenta | Versão mínima |
|------------|--------------|
| Java (JDK) | 21 |
| Maven      | 3.9+ |
| MySQL      | 8.0+ |
| Node.js    | 18+ (apenas para rebuild do frontend) |

---

## 1. Banco de dados

```sql
-- Execute no MySQL como root:
SOURCE scripts/schema.sql;
```

O script cria o banco `carteirinha_db` e as tabelas.

---

## 2. Configuração

Nenhum segredo fica no repositório. A aplicação lê tudo de variáveis de ambiente e não sobe sem as obrigatórias:

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `DB_URL` | Não | URL do MySQL (padrão: `localhost:3306/carteirinha_db`) |
| `DB_USERNAME` | Não | Usuário do banco (padrão: `root`) |
| `DB_PASSWORD` | Sim | Senha do banco |
| `JWT_SECRET` | Sim | Chave de assinatura dos tokens JWT (32 bytes ou mais) |
| `AES_SECRET` | Sim | Chave AES-256 em Base64 (32 bytes), usada na criptografia dos dados |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Para upload de fotos | Credenciais do Cloudinary |

Para gerar chaves novas:

```bash
openssl rand -base64 32   # use uma saída para JWT_SECRET e outra para AES_SECRET
```

### Dados de teste

Os dados de teste só são criados no perfil `dev` (`SPRING_PROFILES_ACTIVE=dev`): um administrador, `admin@unilasalle.br` / `admin123`, e estudantes com matrícula `20240001` a `20240008` / senha `123456`. Não use esse perfil em produção.

---

## 3. Compilar e executar

```bash
# Dentro do diretório do projeto:
mvn clean package -DskipTests

java -jar target/carteirinha-digital-0.0.1-SNAPSHOT.jar
```

A aplicação sobe em **http://localhost:8080**.

---

## 4. (Opcional) Rebuild do frontend

O build já está incluído em `main/resources/static/`. Para recompilar:

```bash
cd ../carteirinha-frontend   # ou onde estiver o projeto React
npm install
npm run build
cp -r dist/* ../TCC/main/resources/static/
```

---

## 5. Fluxo de uso

```
Estudante                          Admin
────────────────────────────────────────────────
1. /cadastro  → cria conta
2. /login     → obtém JWT
3. Dashboard  → envia foto
                                4. /login (admin@…)
                                5. Dashboard admin → aprova foto
6. Dashboard  → QR Code gerado automaticamente
7. QR Code    → validação pública em /api/validacao/verificar?token=…
```

---

## 6. Endpoints principais

| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| POST | `/api/estudantes/cadastro` | Público | Cadastra novo estudante |
| POST | `/api/auth/login` | Público | Login (retorna JWT) |
| GET  | `/api/estudantes/me` | ESTUDANTE | Perfil do estudante |
| POST | `/api/estudantes/upload-foto` | ESTUDANTE | Upload de foto (max 5 MB, JPG/PNG/WEBP) |
| GET  | `/api/estudantes/carteirinha/qrcode` | ESTUDANTE | Gera token de QR Code |
| GET  | `/api/admin/me` | ADMIN | Perfil do admin |
| GET  | `/api/admin/estudantes/pendentes` | ADMIN | Lista fotos pendentes de aprovação |
| PUT  | `/api/admin/estudantes/{id}/aprovar-foto?aprovado=true` | ADMIN | Aprova ou reprova foto |
| GET  | `/api/validacao/verificar?token=…` | Público | Valida QR Code |

---

## 7. Arquitetura

```
carteirinha-digital/
├── main/
│   ├── java/com/unilasalle/carteirinha/digital/
│   │   ├── config/          # SecurityConfig, JwtAuthenticationFilter, WebMvcConfig, DataInitializer
│   │   ├── controller/      # AuthController, EstudanteController, AdminController, ValidacaoController
│   │   ├── dto/             # EstudanteCadastroDTO, EstudanteResponseDTO, LoginRequestDTO, LoginResponseDTO
│   │   ├── entity/          # Estudante, Administrador, Carteirinha, Curso, ValidacaoLog, enums
│   │   ├── repository/      # Spring Data JPA repositories
│   │   ├── security/        # JwtService
│   │   ├── service/         # AuthService, EstudanteService, CarteirinhaService, UploadService
│   │   └── util/            # AesEncryptionService
│   └── resources/
│       ├── application.properties
│       └── static/          # Build do frontend React (index.html + assets)
├── scripts/
│   └── schema.sql           # DDL + dados iniciais
└── pom.xml
```
