# Luồng Hoạt Động End-to-End: Từ Frontend (Mobile) Qua Backend (NestJS)

Tài liệu này giải thích rõ vai trò của từng lớp (**TanStack Query**, **Domain API Service**, **Axios HTTP Client**) và từng bước một request đi từ màn hình Mobile (`@apex/mobile`) qua `Apex-Backend` xuống PostgreSQL rồi quay trở về giao diện.

---

## 1. Phân Biệt Nhanh: Mỗi Lớp Làm Nhiệm Vụ Gì?

| Lớp | File trong dự án | Nhiệm vụ chính | Ví dụ |
| :--- | :--- | :--- | :--- |
| **1. UI Screen** | `app/**/*.tsx` | Hiển thị giao diện, nhận thao tác người dùng, **không** gọi API trực tiếp | Màn hình danh sách làng nghề, nút "Lưu làng nghề" |
| **2. TanStack Query** | `src/hooks/queries/useApiQueries.ts`<br>`src/services/query/queryClient.ts` | **Quản lý Cache & Server State**: giữ cache theo `queryKey`, cấp `isLoading`/`error`, quyết định có dùng cache hay gọi mạng, retry khi lỗi mạng, làm tươi cache (`invalidateQueries`) | `useVillagesQuery()`, `useToggleSaveVillageMutation()` |
| **3. Domain API Service** | `src/services/api/*.service.ts` | **Phiên dịch nghiệp vụ $\leftrightarrow$ HTTP**: biết chính xác endpoint nào (`/villages`, `/auth/login`), method gì (`GET`/`POST`), truyền params/body ra sao, có bắt buộc đăng nhập (`requiresAuth`) không, validate dữ liệu bằng Zod và chuẩn hóa kết quả trả về | `VillageService.getVillages()`, `AuthService.login()`, `UserService.toggleSaveVillage()` |
| **4. Axios HTTP Client** | `src/services/http/httpClient.ts`<br>`refreshManager.ts`, `apiError.ts`, `apiSchemas.ts` | **Vận chuyển HTTP cấp thấp**: gắn `Base URL`, `timeout`, `Authorization: Bearer <token>`, tự động `POST /auth/refresh` nếu `401` (single-flight), bóc vỏ response Backend và chuẩn hóa mọi lỗi thành `AppApiError` | `httpClient`, `requestEnvelope()`, `requestData()` |

> **Tóm lại — "Domain API làm gì?"**  
> Nếu **TanStack Query** là *kho lưu trữ & điều phối cache*, **Axios** là *người giao hàng (chạy HTTP)*, thì **Domain API Service** là *người viết đơn hàng theo từng phòng ban nghiệp vụ* (`AuthService`, `VillageService`, `QuizService`, `UserService`...):
> 1. Che giấu URL endpoint (`/villages`, `/explorer/saved/villages/:id`) khỏi UI và TanStack Query.
> 2. Đánh dấu quyền truy cập cho từng API (`skipAuth: true` cho public/login, `requiresAuth: true` cho API cần đăng nhập).
> 3. Gắn Zod schema (`responseSchema`) để kiểm tra dữ liệu Backend trả về đúng hợp đồng (API Contract).
> 4. Thực hiện xử lý thuần nghiệp vụ (ví dụ `AuthService.login` tự lưu `accessToken` + `refreshToken` vào `Expo SecureStore`, `AuthService.logout` gọi API revoke rồi xóa token).

---

## 2. Sơ Đồ Luồng Tổng Thể (FE $\rightarrow$ BE $\rightarrow$ FE)

```mermaid
sequenceDiagram
    autonumber
    participant UI as Screen (React Native)
    participant TQ as TanStack Query (Cache & State)
    participant API as Domain API Service
    participant AX as Axios httpClient + Interceptors
    participant BE as NestJS Backend (/api/v1)
    participant DB as Prisma + PostgreSQL

    UI->>TQ: Gọi hook (vd: useVillagesQuery / useMutation)
    alt Cache còn hạn (staleTime = 60s)
        TQ-->>UI: Trả dữ liệu ngay từ RAM cache
    else Cache chưa có hoặc đã cũ
        TQ->>API: Gọi hàm nghiệp vụ (vd: VillageService.getVillages)
        API->>AX: requestEnvelope({ url, method, params, requiresAuth })
        AX->>AX: Request Interceptor (gắn Bearer token / chặn Guest nếu requiresAuth)
        AX->>BE: HTTP Request (BaseURL + Endpoint + Headers + Timeout)
        BE->>BE: Helmet -> CORS -> ThrottlerGuard -> JwtAuthGuard -> RolesGuard -> ValidationPipe
        BE->>DB: Controller -> Service -> Repository -> Prisma Query
        DB-->>BE: Dữ liệu / Lỗi DB
        alt Thành công (2xx)
            BE-->>AX: TransformResponseInterceptor ({ success: true, data, ... })
            AX->>AX: parseApiEnvelope() + Zod validate
            AX-->>API: Trả data sạch
            API-->>TQ: Trả kết quả đúng kiểu TypeScript
            TQ-->>UI: Lưu cache + Render giao diện
        else Lỗi 401 (Token hết hạn hợp lệ)
            BE-->>AX: AllExceptionsFilter ({ success: false, statusCode: 401 })
            AX->>BE: Single-flight POST /auth/refresh (chỉ 1 request)
            BE-->>AX: Cặp accessToken + refreshToken mới
            AX->>AX: Lưu SecureStore & Retry request cũ tối đa 1 lần
        else Lỗi khác (400/403/500/Network/Timeout)
            BE-->>AX: AllExceptionsFilter ({ success: false, ... })
            AX->>AX: normalizeApiError() -> AppApiError
            AX-->>API: Throw AppApiError
            API-->>TQ: Throw AppApiError
            TQ->>TQ: shouldRetryQuery() (không retry 401/403/400)
            TQ-->>UI: Trả error (AppApiError) an toàn cho UI
        end
    end
```

---

## 3. Giải Thích Chi Tiết Từng Bước Đi

### Giai đoạn 1: Phía Frontend (`Apex-Frontend/apps/mobile`)

#### Bước 1 — Screen gọi Hook của TanStack Query
- Màn hình không gọi `axios` hay `fetch`, chỉ gọi hook trong `src/hooks/queries/useApiQueries.ts` (ví dụ `useVillagesQuery({ page: 1 })` hoặc `useToggleSaveVillageMutation()`).
- Với `useQuery`: TanStack Query kiểm tra `queryKeys` (ví dụ `['villages', 'list', { page: 1 }]`) trong RAM. Nếu dữ liệu còn mới (`staleTime: 60s`), trả ngay cho UI mà không gọi xuống dưới.

#### Bước 2 — TanStack Query gọi Domain API Service
- Nếu cần lấy dữ liệu mới từ server, TanStack Query gọi `queryFn` $\rightarrow$ thực thi hàm trong `src/services/api/*.service.ts` (ví dụ `VillageService.getVillages(params)` hoặc `UserService.toggleSaveVillage(id)`).
- Domain API Service quyết định:
  - Đường dẫn tương đối (`/villages`, `/auth/login`, `/explorer/saved`).
  - Phương thức (`GET`, `POST`, ...).
  - Cờ bảo mật: `skipAuth: true` (không gửi token) hoặc `requiresAuth: true` (bắt buộc phải có token).
  - Schema kiểm tra dữ liệu (`responseSchema` của Zod) nếu cần.

#### Bước 3 — Request Interceptor của Axios (`src/services/http/httpClient.ts`)
- Domain API gọi `requestEnvelope()` hoặc `requestData()` trên **1 Axios instance dùng chung (`httpClient`)**.
- Trước khi gói tin rời khỏi điện thoại, **Request Interceptor** chạy qua các bước:
  1. Gắn `Content-Type: application/json` (trừ `FormData`) và `Accept: application/json`.
  2. Nếu `skipAuth: true`: xóa `Authorization` header (dùng cho login/register/refresh/health).
  3. Ngược lại, đọc `accessToken` từ `Expo SecureStore` (`src/services/tokenStorage.ts`).
  4. **Chặn Guest**: Nếu API có `requiresAuth: true` mà không có `accessToken`, interceptor **từ chối ngay lập tức** với `AppApiError` (`AUTH_REQUIRED`, HTTP 401) — không tốn request mạng lên Backend.
  5. Nếu có `accessToken`: tự động gắn `Authorization: Bearer <accessToken>`.
- Axios gửi request tới `EXPO_PUBLIC_API_URL` (ví dụ `http://localhost:3000/api/v1/...`) với thời gian chờ tối đa `EXPO_PUBLIC_API_TIMEOUT_MS` (`15000ms`).

---

### Giai đoạn 2: Phía Backend (`Apex-Backend`)

Khi HTTP request chạm tới NestJS Server (`src/main.ts` và `src/app.module.ts`), nó đi qua đường ống (pipeline) theo đúng thứ tự sau:

#### Bước 4 — Security & CORS (`src/main.ts`)
- `helmet()` gắn các HTTP security headers.
- `enableCors()` kiểm tra origin hợp lệ.
- Global prefix `/api/v1` định tuyến request vào đúng Controller.

#### Bước 5 — Guards (`src/app.module.ts`)
1. **`ThrottlerGuard`**: Kiểm tra giới hạn tần suất gọi API (rate limit, mặc định cấu hình theo `THROTTLE_TTL` / `THROTTLE_LIMIT`, riêng `/auth/login` và `/auth/refresh` có `@Throttle` riêng chặt hơn).
2. **`JwtAuthGuard`** (`src/common/guards/jwt-auth.guard.ts`):
   - Nếu route có decorator `@Public()` (như `/health`, `/auth/login`, `/craft-villages`) $\rightarrow$ cho qua.
   - Nếu là route bảo vệ $\rightarrow$ giải mã JWT trong `Authorization: Bearer <token>` qua `JwtStrategy` (`src/modules/auth/strategies/jwt.strategy.ts`). Nếu token sai hoặc hết hạn $\rightarrow$ ném `401 Unauthorized`.
3. **`RolesGuard`** (`src/common/guards/roles.guard.ts`):
   - Nếu route có `@Roles(UserRole.ADMIN)` (như `GET /api/v1/users`) $\rightarrow$ kiểm tra `user.role`. Không đủ quyền $\rightarrow$ ném `403 Forbidden`.

#### Bước 6 — `LoggingInterceptor` & `ValidationPipe`
- `LoggingInterceptor`: Ghi nhận thời điểm bắt đầu request.
- `createGlobalValidationPipe()` (`src/common/pipes/validation.pipe.ts`): Kiểm tra `body` / `query` / `params` dựa trên DTO (`class-validator`). Nếu sai định dạng hoặc dư field lạ (`forbidNonWhitelisted: true`) $\rightarrow$ ném `400 Bad Request` kèm mảng lỗi chi tiết.

#### Bước 7 — Tầng Nghiệp Vụ & Database (`Controller -> Service -> Repository -> Prisma`)
- **Controller** (`src/modules/<domain>/controllers/`): Nhận dữ liệu đã validate và `@CurrentUser()`, gọi sang Service.
- **Service** (`src/modules/<domain>/services/`): Xử lý logic nghiệp vụ (kiểm tra điều kiện, hash password, tạo/xoay vòng refresh token, tính toán...).
- **Repository** (`src/modules/<domain>/repositories/`): Thực hiện truy vấn thông qua `PrismaService` (`src/database/prisma.service.ts`) xuống **PostgreSQL**.

#### Bước 8 — Đóng gói Response / Bắt Exception
- **Nếu thành công**: `TransformResponseInterceptor` (`src/common/interceptors/transform-response.interceptor.ts`) tự động bọc dữ liệu trả về theo chuẩn:
  ```json
  {
    "success": true,
    "statusCode": 200,
    "message": "Success",
    "data": { ... },
    "timestamp": "...",
    "path": "/api/v1/..."
  }
  ```
- **Nếu có lỗi**: `AllExceptionsFilter` (`src/common/filters/all-exceptions.filter.ts`) bắt mọi lỗi và trả về chuẩn:
  ```json
  {
    "success": false,
    "statusCode": 400,
    "error": "BadRequestException",
    "message": ["email must be an email"],
    "timestamp": "...",
    "path": "/api/v1/..."
  }
  ```

---

### Giai đoạn 3: Response Quay Về Frontend

#### Bước 9 — Response Interceptor của Axios (`httpClient.ts`)
- **Nếu `2xx`**:
  - `parseApiEnvelope()` (`apiSchemas.ts`) kiểm tra `success: true`, xác thực `data` bằng Zod schema (nếu Domain Service có truyền `responseSchema`), hỗ trợ `null` / mảng rỗng `[]` / phân trang `{ items, meta }`, rồi trả `data` sạch về Domain API Service.
- **Nếu lỗi `401` (Access Token hết hạn)**:
  - Chỉ tự động refresh khi thỏa đủ điều kiện: request chưa từng retry (`!_retry`), không phải `skipAuth`/`skipRefresh`, có gắn token lúc gửi (`_hadAuthToken`), và không phải các API `/auth/login`, `/auth/register`, `/auth/refresh`, `/auth/logout`.
  - `refreshAccessToken()` (`refreshManager.ts`) dùng biến `activeRefreshPromise` (**single-flight mutex**): nếu có nhiều API cùng nhận `401` tại một thời điểm, chỉ **1** request `POST /api/v1/auth/refresh` được gửi đi.
  - Refresh thành công $\rightarrow$ lưu cặp token mới vào `SecureStore` $\rightarrow$ gắn token mới và **retry lại request ban đầu tối đa 1 lần**.
  - Refresh thất bại $\rightarrow$ xóa sạch token trong `SecureStore`, kích hoạt `onAuthSessionExpired` để đăng xuất và xóa cache `auth`/`user` trên TanStack Query.
- **Nếu lỗi khác (400, 403, 404, 500, mất mạng, timeout)**:
  - `normalizeApiError()` (`apiError.ts`) chuyển thành `AppApiError` với `category` rõ ràng (`VALIDATION_ERROR`, `AUTHORIZATION_ERROR`, `HTTP_ERROR`, `NETWORK_ERROR`, `TIMEOUT_ERROR`, `UNKNOWN_ERROR`) và câu thông báo thân thiện (không lộ `AxiosError` hay stack trace).

#### Bước 10 — Domain API Service & TanStack Query cập nhật UI
- Domain API Service nhận `data` sạch (hoặc ném `AppApiError`) trả về cho TanStack Query.
- TanStack Query:
  - Nếu thành công: lưu `data` vào cache theo `queryKey`; nếu là `useMutation`, chạy `onSuccess` để `invalidateQueries` các cache liên quan (ví dụ lưu làng nghề xong thì tự làm mới danh sách đã lưu).
  - Nếu thất bại: kiểm tra `shouldRetryQuery()` — tự động thử lại tối đa 2 lần nếu là lỗi mạng/timeout/5xx, **dừng ngay** nếu là lỗi Auth/Validation, rồi trả `error` (`AppApiError`) ra Screen để hiển thị thông báo cho người dùng.
