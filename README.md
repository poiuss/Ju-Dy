## 로컬 테스트 방법

### 1. 백엔드 실행

```bash
cd C:\...\Ju-Dy\backend
python -m uvicorn main:app --reload --port 8000
```

### 2. 프론트엔드 실행 (새 터미널)

```bash
cd C:\...\Ju-Dy\frontend
npm run dev
```

브라우저에서 → **http://localhost:5174**

---

### 3. 테스트 계정

```bash
e-mail: test@safeinvest.dev
password: Test1234!
```

### 4. 배포 주소

```bash
https://safeinvest-ai.vercel.app/
```

### 5. PWA 실행 (브라우저에서 앱으로 설치 가능)

```bash
cd C:\...\Ju-Dy\frontend
npm install
npm run dev
```

### 6. 모바일 접속용
```bash
npm run dev -- --host 0.0.0.0
http://172.30.1.81:5173/
```

```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```