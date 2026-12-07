# LUMER – Hệ thống quản lý học tập trực tuyến (LMS) theo kiến trúc microservices

LUMER là nền tảng học trực tuyến gồm giao diện Next.js và các dịch vụ backend FastAPI tách biệt. Hệ thống hỗ trợ quản lý khóa học, học tập, thi trắc nghiệm và theo dõi tiến độ. Dự án được triển khai bằng Docker và Kubernetes, với CI/CD qua GitHub Actions.

> Đồ án Niên luận – Mạng máy tính và Truyền thông dữ liệu (MMT & TTDL).

## Tính năng chính

- **Xác thực và phân quyền**: đăng ký, đăng nhập, đăng nhập bằng Google, quản lý vai trò và hồ sơ người dùng (JWT).
- **Quản lý khóa học**: môn học (subject), khóa học, chương trình đào tạo (curriculum), đề cương (syllabus), module, bài học, tài liệu bài học, bài tập, bài trình chiếu, thẻ (tag), cộng tác viên và giảng viên.
- **Học tập và tiến độ**: ghi danh, tiến độ bài học, tiến độ video, ghi chú cá nhân, bình luận, chứng chỉ.
- **Kiểm tra và đánh giá**: ngân hàng câu hỏi, nhóm câu hỏi (pool), bài quiz, nộp bài, chi tiết bài làm, đánh giá chéo (peer review).
- **Cấu hình tập trung**: `config_service` cấp cấu hình cho các service khác, và `sync_env.py` tự đồng bộ file `.env`.
- **Giao diện theo vai trò**: quản trị viên, quản lý đào tạo, quản lý giảng viên, tester và sinh viên.

## Kiến trúc

```
                    ┌──────────────┐
                    │  Frontend    │  Next.js 15 / React 19 / Tailwind 4
                    └──────┬───────┘
         ┌──────────┬──────┴─────┬───────────────┐
         ▼          ▼            ▼               ▼
   user_service  course_service  quiz_exam_service  learning_progress_service
         │          │            │               │
         └──────────┴─────┬──────┴───────────────┘
                          ▼
                     PostgreSQL            config_service (cấu hình tập trung)
```

| Thành phần | Mô tả |
|---|---|
| `frontend` | Giao diện web Next.js (App Router, TypeScript, Tailwind CSS, CKEditor 5) |
| `backend/service/user_service` | Người dùng, vai trò, hồ sơ, đăng nhập, Google OAuth |
| `backend/service/course_service` | Khóa học, chương trình, bài học, tài liệu, đề cương |
| `backend/service/quiz_exam_service` | Câu hỏi, quiz, bài nộp, peer review |
| `backend/service/learning_progress_service` | Ghi danh, tiến độ, ghi chú, bình luận, chứng chỉ |
| `backend/service/auth_service` | Dịch vụ xác thực (phần khung) |
| `backend/service/config_service` | Lưu và cấp cấu hình cho các service |
| `k8s/` | Manifest Kubernetes (backend, frontend, postgres, storage, secrets) |
| `.github/workflows/deploy.yml` | Pipeline build image, đẩy lên Docker Hub và deploy lên K8s |

## Công nghệ sử dụng

- **Backend**: Python 3.11, FastAPI, SQLModel/SQLAlchemy, Pydantic v2, PostgreSQL, JWT (PyJWT, python-jose), bcrypt, Google Auth.
- **Frontend**: Next.js 15 (Turbopack), React 19, TypeScript, Tailwind CSS 4, CKEditor 5, jsPDF, html2canvas, `@react-oauth/google`.
- **DevOps**: Docker (multi-stage, build bằng `uv`), Kubernetes, Nginx, GitHub Actions.

## Cấu trúc thư mục

```
.
├── .github/workflows/deploy.yml
├── backend/service/
│   ├── auth_service/
│   ├── config_service/
│   ├── course_service/
│   ├── learning_progress_service/
│   ├── quiz_exam_service/
│   └── user_service/
│       └── app/{api,core,crud,models,schemas}/
├── frontend/
│   └── src/{app,actions,components}/
└── k8s/
```

## Yêu cầu

- Python 3.11+
- Node.js 20+ và npm
- PostgreSQL
- Docker (tùy chọn) và kubectl (nếu triển khai K8s)
- Google OAuth Client ID (nếu dùng đăng nhập Google)

## Chạy cục bộ

### 1. Backend

Thực hiện cho từng service (`user_service`, `course_service`, `quiz_exam_service`, `learning_progress_service`):

```bash
cd backend/service/<tên_service>
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
cp .env_example .env      # điền giá trị thật
python -m uvicorn app.main:app --reload --port <cổng>
```

Mỗi service dùng một cổng riêng. Tài liệu API tự sinh có tại `http://127.0.0.1:<cổng>/docs`.

Ví dụ biến môi trường của `user_service`:

```env
FRONTEND_HOST=
BACKEND_USER_URL=
USERS_DB_URL=
BACKEND_CORS_ORIGINS=
CLIENT_ID=
CLIENT_SECRET_KEY=
SECRET_KEY=
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_DAYS=1
```

**Cấu hình tập trung (tùy chọn)**: chạy `config_service` (mặc định `http://127.0.0.1:8005`), sau đó chạy `python sync_env.py` cạnh file `.env` của service để tự cập nhật cấu hình. Dùng `--reload-include ".env"` để uvicorn tự khởi động lại khi `.env` đổi.

### 2. Frontend

```bash
cd frontend
npm install
cp .env_example .env      # điền URL các service
npm run dev
```

Truy cập `http://localhost:3000`.

```env
NEXT_PUBLIC_FRONTEND=
NEXT_PUBLIC_USER_BACKEND_URL=
NEXT_PUBLIC_COURSE_BACKEND_URL=
NEXT_PUBLIC_EXAM_BACKEND_URL=
NEXT_PUBLIC_PROGRESS_BACKEND_URL=
NEXT_PUBLIC_GOOGLE_CLIENT_ID=
```

## Docker

```bash
cd backend/service/user_service
docker build -t lumer-user-service .
docker run -p 8000:8000 --env-file .env lumer-user-service
```

Frontend và các service backend khác có `Dockerfile` riêng theo cách tương tự.

## Triển khai (CI/CD)

Khi push lên nhánh `main` có thay đổi trong `backend/service/**`, `frontend/**`, `k8s/**` hoặc `.github/workflows/**`, workflow `Build and Deploy to K8s` sẽ:

1. Build và đẩy image của 4 backend service và frontend lên Docker Hub.
2. Áp dụng các manifest trong `k8s/` lên cụm Kubernetes.

Secrets cần khai báo trong GitHub: `DOCKER_USERNAME`, `DOCKER_PASSWORD` và các secret kết nối cụm K8s theo `deploy.yml`.
