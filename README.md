# Bai tap 3 - Tich hop Spring Security co ban

## Phan tich

Neu project chua co dependency `spring-boot-starter-security`, request khong di qua `SecurityFilterChain`. Khi client goi `/products`, request duoc `DispatcherServlet` map truc tiep vao `ProductController`, nen danh sach san pham duoc tra ve ma khong can dang nhap.

Nguyen nhan goc re:

- Chua co dependency Spring Security.
- Chua co cau hinh xac thuc va phan quyen.
- Controller khong tu kiem tra danh tinh nguoi dung.

## Cach xu ly

- Them `spring-boot-starter-security`.
- Cau hinh user mac dinh trong `application.properties`.
- Tao `SecurityFilterChain`:
  - `/` public.
  - Moi request khac can dang nhap.

## Tai khoan test

| Username | Password | Role |
|---|---|---|
| `admin` | `password123` | `ADMIN` |

## Chay project

```bash
mvn spring-boot:run
```

Ung dung chay o:

```text
http://localhost:8083
```

## Test nhanh

- `GET /`: public.
- `GET /products` khi chua dang nhap: bi yeu cau dang nhap.
- Dang nhap bang `admin/password123`, sau do `GET /products`: xem duoc danh sach san pham.

