---
layout: post
title: "SafeShare - Go로 파일 공유 서비스를 만들고 배포하기"
date: 2026-12-03 01:30:00 +0900
categories: [개발]
tags: [Go, SafeShare, Vercel, Vercel Blob, JavaScript, 웹 개발, 파일 업로드, 배포]
---

# Golang Upload

## 1. 프로젝트 소개

이번 프로젝트에서는 Go를 활용해 파일 업로드 및 공유 서비스를 개발했다.

프로젝트 이름은 **SafeShare**로, 사용자가 파일을 업로드하면 공유 링크를 생성하고 해당 링크를 통해 다른 사람도 파일을 다운로드할 수 있는 서비스다.

처음에는 Go의 HTTP 서버와 파일 시스템을 활용해 간단한 파일 업로드·다운로드 기능을 구현하는 것부터 시작했다.

하지만 개발을 진행하면서 단순히 로컬에서 동작하는 프로그램을 만드는 것과 실제 인터넷에서 사용할 수 있는 서비스를 배포하는 것은 꽤 다르다는 사실을 알게 됐다.

특히 Vercel에 배포하면서 파일 저장 방식, 서버리스 환경의 요청 크기 제한, 인증 키 관리 등 여러 문제를 해결해야 했다.

**프로젝트 목표**
- Go 기반 파일 업로드 및 다운로드 API 구현
- 파일 공유 링크 생성
- 허용된 파일 형식만 업로드
- 최대 파일 크기 10MB 제한
- 공용 API Key를 통한 업로드 인증
- Vercel을 이용한 실제 서비스 배포

최종 서비스: [SafeShare 서비스](https://safesharing.vercel.app/)

GitHub: [GitHub 저장소](https://github.com/pms0602/safeshare)

![실제 SafeShare 화면](/assets/images/golang/golang.png)

### 서비스 이용 안내

SafeShare는 파일 업로드 시 공용 API Key 인증이 필요하다.

공용 API Key가 필요한 경우 **개인적으로 연락해 주시면 전송해 드리겠습니다.**

API Key 없이도 기존에 발급된 공유 링크를 통한 파일 다운로드는 가능하다.

## 2. 개발 환경 및 프로젝트 구조

개발은 Windows 환경에서 진행했으며, VS Code와 PowerShell을 사용했다.

주요 기술은 다음과 같다.

| 기술 | 사용 목적 |
|---|---|
| Go | 백엔드 서버 및 API 개발 |
| HTML/CSS | 웹 페이지 구성 |
| JavaScript | 브라우저 파일 선택 및 업로드 처리 |
| @vercel/blob/client | 브라우저에서 Vercel Blob으로 직접 업로드 |
| esbuild | JavaScript 번들링 |
| Vercel | 서비스 배포 및 서버리스 API 실행 |
| Vercel Blob | 업로드 파일 저장 |
| GitHub | 소스 코드 관리 |
| Node.js / npm | 개발 도구 및 패키지 관리 |

여기서 Node.js는 개발 과정에서 npm 패키지를 설치하고 esbuild를 실행하기 위한 도구로 사용했다. 최종 업로드 인증 API의 백엔드 실행 환경은 Go다.

최종 프로젝트의 주요 구조는 다음과 같다.

```text
safeshare/
├── api/
│   └── upload-go.go
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   └── handler/
│       ├── upload.go
│       ├── download.go
│       └── blob_upload.go
├── web/
│   ├── static/
│   │   ├── app-entry.js
│   │   ├── app.js
│   │   └── style.css
│   ├── templates/
│   │   └── index.html
│   └── embed.go
├── data/
│   └── uploads/
└── go.mod
```

`app-entry.js`는 프론트엔드 JavaScript 원본 코드이고, `app.js`는 브라우저에서 실행할 수 있도록 번들링한 파일이다.

백엔드 API는 Go로 구현했으며, 프론트엔드는 HTML, CSS, JavaScript로 구성했다.

## 3. Go 백엔드 구현

가장 먼저 Go의 HTTP 서버를 활용해 파일 업로드 기능을 구현했다.

파일을 업로드하면 서버에서 파일을 전달받고, 저장할 파일 이름을 별도로 생성해 저장하는 방식이다.

기본적으로 다음 기능을 구현했다.

- HTTP 서버 실행
- `/api/health`를 통한 서버 상태 확인
- `/api/upload`를 통한 파일 업로드
- `/download/{id}`를 통한 파일 다운로드
- 파일 크기 및 확장자 검사
- 파일 ID를 통한 다운로드 경로 관리

서버가 정상적으로 실행되는지 확인하기 위해 다음과 같은 요청을 사용했다.

```powershell
curl.exe http://localhost:8080/api/health
```

정상적으로 실행되면 다음과 같은 응답을 받을 수 있었다.

```json
{
  "service": "SafeShare",
  "status": "ok"
}
```

파일 업로드 테스트는 다음과 같이 진행했다.

```powershell
curl.exe -i -X POST `
  -F "file=@sample.txt" `
  http://localhost:8080/api/upload
```

처음에는 로컬 파일 시스템에 업로드 파일을 저장하는 방식으로 구현했다.

하지만 이 방식은 이후 배포 단계에서 문제가 됐다.

## 4. Vercel 배포 과정에서 발생한 문제

Go 서버가 로컬에서 정상적으로 작동하는 것을 확인한 뒤 Vercel 배포를 시도했다.

그런데 로컬 환경과 Vercel의 실행 환경에는 중요한 차이가 있었다.

로컬에서는 서버가 실행되는 동안 파일 시스템에 파일을 저장할 수 있지만, Vercel의 서버리스 환경에서는 로컬 파일 시스템을 영구 저장소처럼 사용할 수 없다.

즉, 파일이 업로드되더라도 서버리스 함수의 로컬 저장 공간에만 의존하면 안정적인 파일 공유 서비스를 운영하기 어렵다.

이 문제를 해결하기 위해 외부 파일 저장소를 사용하기로 했다.

### Vercel Blob 도입

최종적으로 Vercel Blob을 파일 저장소로 선택했다.

기존에는 다음과 같은 구조였다.

```text
사용자
  ↓
Go 서버
  ↓
로컬 파일 시스템
```

변경한 구조는 다음과 같다.

```text
사용자 브라우저
  ↓
Go API
  ↓
API Key 검증 및 업로드 토큰 발급
  ↓
브라우저에서 Vercel Blob으로 직접 업로드
  ↓
Vercel Blob
  ↓
공유 및 다운로드 링크 생성
```

이 구조에서는 Go 서버가 파일 자체를 전달받아 저장하는 대신, 업로드 권한을 검증하고 클라이언트 업로드에 필요한 토큰을 발급한다.

이후 브라우저가 Vercel Blob에 직접 파일을 업로드한다.

이 과정에서 JavaScript 패키지인 `@vercel/blob/client`를 사용했다.

```powershell
npm install @vercel/blob
```

이 패키지는 브라우저에서 Vercel Blob 업로드 기능을 사용하기 위한 클라이언트 라이브러리다. 패키지를 설치하고 번들링하는 과정에는 Node.js와 npm을 사용하지만, 실제 업로드 인증 API는 Go로 처리한다.

### 또 다른 문제: Vercel 요청 크기 제한

기존처럼 서버가 파일을 직접 전달받는 방식은 Vercel 서버리스 함수의 요청 본문 크기 제한에도 영향을 받는다.

Vercel에서 일반적인 함수 요청 본문에는 4.5MB 제한이 있기 때문에 10MB 파일 업로드를 기존 방식으로 처리하기 어려웠다.

이를 해결하기 위해 Vercel Blob의 클라이언트 직접 업로드 방식을 적용했다.

이렇게 하면 파일 자체를 일반적인 서버리스 함수 요청 본문으로 전달하는 대신, 서버에서 업로드 권한을 확인하고 브라우저가 Blob에 직접 업로드하게 된다.

---

## 5. API Key 인증 및 파일 검증

파일 업로드를 누구나 자유롭게 요청할 수 있도록 두는 대신, 공용 API Key를 입력해야 업로드할 수 있도록 구성했다.

다운로드는 별도의 인증 없이 공유 링크를 가진 사람이 접근할 수 있도록 유지했다.

### Go 기반 API Key 검증

최종 구현에서는 Node.js의 인증 함수를 사용하는 대신 Go 백엔드에서 API Key를 검증하도록 구성했다.

Go의 `crypto/subtle` 패키지를 이용하면 문자열 비교 과정에서 시간 차이에 따른 정보 노출을 줄이는 상수 시간 비교를 사용할 수 있다.

이렇게 인증 처리도 Go 백엔드에서 담당하도록 구성했다.

### 환경변수 관리

인증 키를 소스 코드에 직접 작성하지 않고 Vercel 환경변수로 관리했다.

사용한 환경변수 이름은 다음과 같다.

```text
SAFESHARE_UPLOAD_KEY
```

Production, Preview, Development 환경에 각각 설정했다.

또한 `.env*`, `upload-key.txt`, `.vercel`, `node_modules/` 등을 `.gitignore`에 추가해 인증 정보와 불필요한 파일이 GitHub에 올라가지 않도록 했다.

### 파일 크기 제한

최대 파일 크기는 10MB로 설정했다.

```go
const MAX_FILE_SIZE = 10 * 1024 * 1024
```

Vercel Blob 업로드 토큰 발급 옵션에도 제한을 적용했다.

```javascript
return {
    allowedContentTypes,
    maximumSizeInBytes: MAX_FILE_SIZE,
    addRandomSuffix: true,
};
```

위 코드는 브라우저 업로드에 사용하는 Blob 클라이언트 옵션의 예시다. 실제 토큰 발급과 권한 검증은 Go API에서 처리한다.

### 허용 파일 형식

다음 확장자만 허용하도록 구성했다.

```javascript
const allowedExtensions = [
    ".txt",
    ".pdf",
    ".png",
    ".jpg",
    ".jpeg",
];
```

MIME 타입도 별도로 제한했다.

```javascript
const allowedContentTypes = [
    "text/plain",
    "application/pdf",
    "image/png",
    "image/jpeg",
];
```

브라우저에서 먼저 파일을 검사하고, Go 서버에서도 업로드 토큰 발급 전에 확장자와 요청 정보를 검사하도록 구성했다.

---

## 6. 프론트엔드 구현

사용자가 복잡한 명령어를 입력하지 않고 웹 페이지에서 파일을 업로드할 수 있도록 UI를 구현했다.

주요 기능은 다음과 같다.

- 파일 선택
- 드래그 앤 드롭
- 파일 크기 및 확장자 검사
- 업로드 진행률 표시
- 업로드 완료 후 공유 링크 표시
- 링크 복사
- 다운로드 링크 제공

업로드 영역의 아이콘은 화살표 대신 문서 모양으로 구성했다.

사용자가 파일을 선택하면 JavaScript에서 파일 정보를 검사하고, 업로드가 시작되면 진행률을 표시하도록 했다.

실제 업로드 과정에서는 JavaScript 클라이언트 라이브러리를 통해 Go API에 업로드 권한을 요청하고, 발급받은 토큰을 사용해 Vercel Blob으로 파일을 직접 전송한다.

또한 업로드 API Key를 입력하는 필드를 추가했다.

업로드가 완료되면 입력했던 키를 화면에서 비우도록 처리했다.

### JavaScript 번들링

Vercel Blob 클라이언트 패키지를 브라우저에서 사용할 수 있도록 esbuild를 활용했다.

```powershell
npx esbuild .\web\static\app-entry.js `
  --bundle `
  --platform=browser `
  --format=iife `
  --outfile=.\web\static\app.js
```

여기서 `app-entry.js`는 원본 소스 코드이고, `app.js`는 브라우저에서 사용할 수 있도록 번들링한 파일이다.

이 과정에서 Node.js는 빌드 도구를 실행하는 개발 환경의 도구로 사용되며, 최종 서비스의 업로드 인증 백엔드로 실행되는 것은 아니다.

---

## 7. 개발 과정에서 겪은 시행착오

이번 프로젝트에서 가장 많은 시간을 사용한 부분은 기능 구현 자체보다 배포 환경에 맞게 문제를 해결하는 과정이었다.

### ① Vercel Blob 토큰을 로컬에서 찾을 수 없었던 문제

처음에는 로컬에서도 `vercel dev`로 API를 실행해 테스트하려고 했다.

그런데 다음과 같은 오류가 발생했다.

```text
Vercel Blob: No read-write token found.
Either configure the BLOB_READ_WRITE_TOKEN environment variable,
or pass a token option to your calls.
```

Vercel 환경변수를 로컬로 가져오기 위해 `vercel env pull`도 실행했다.

하지만 Blob 토큰과 같은 민감한 값은 로컬 파일에 실제 값 대신 민감정보 대체 문자열로 표시됐다.

이 때문에 로컬에서는 Blob 업로드 테스트를 진행할 수 없었다.

결국 Vercel Preview 환경에 배포해 실제 Blob 토큰이 연결된 상태에서 테스트하는 방식으로 진행했다.

### ② Vercel API가 응답하지 않는 문제

처음에는 `/api/upload`에 요청했을 때 응답이 제대로 돌아오지 않는 문제가 있었다.

최종적으로는 Go 기반 업로드 API인 `/api/upload-go`를 사용하도록 변경했다.

API 함수의 요청 처리 방식을 수정한 뒤 다시 배포했고, 이후 GET 요청에서 다음 응답을 확인했다.

```json
{
  "error": "Method Not Allowed"
}
```

이 응답은 GET 요청을 허용하지 않도록 의도한 동작이었다.

즉, API가 정상적으로 요청을 처리하고 있다는 것을 확인할 수 있었다.

### ③ 잘못된 JSON 요청

Vercel Blob 클라이언트 업로드는 단순한 빈 JSON 요청으로 테스트할 수 없었다.

처음에는 `{}`를 전달했는데 다음 오류가 발생했다.

```json
{
  "error": "Vercel Blob: Invalid event type"
}
```

Blob 클라이언트가 사용하는 이벤트 형식에 맞춰 요청을 만들어야 했다.

확인한 이벤트 구조는 다음과 같았다.

```json
{
  "type": "blob.generate-client-token",
  "payload": {
    "pathname": "test.txt",
    "multipart": false,
    "clientPayload": "API_KEY"
  }
}
```

이 요청을 통해 Go 서버의 토큰 발급 과정을 직접 테스트할 수 있었다.

### ④ PowerShell에서 JSON 전달이 제대로 되지 않는 문제

처음에는 PowerShell 변수에 JSON을 저장한 뒤 Vercel CLI의 `-d` 옵션으로 직접 전달했다.

하지만 따옴표 처리 문제로 JSON 파싱 오류가 발생했다.

```text
Expected property name or '}' in JSON
```

이를 해결하기 위해 JSON을 임시 파일에 저장하고 파일을 전달하는 방식으로 변경했다.

```powershell
[System.IO.File]::WriteAllText(
    "$PWD\test-request.json",
    $body,
    [System.Text.UTF8Encoding]::new($false)
)
```

이후 다음과 같이 요청했다.

```powershell
vercel curl https://safesharing-deeo3ugbn-soar-icarus.vercel.app/api/upload-go `
    -X POST `
    -H "Content-Type: application/json" `
    -d "@test-request.json"
```

UTF-8 BOM 없이 파일을 저장하고 JSON을 전달하자 파싱 오류가 해결됐다.

### ⑤ API Key 인증 실패

처음에는 서버에서 다음 응답이 반환됐다.

```json
{
  "error": "Invalid API Key"
}
```

이때는 요청 형식 자체는 정상적으로 전달됐지만 입력한 인증 키가 서버에 저장된 값과 일치하지 않았던 것이다.

사이트에서 실제 업로드에 성공했던 키를 다시 입력해 테스트했고, 정상적으로 토큰을 발급받을 수 있었다.

이 과정을 통해 단순히 API가 응답하는 것뿐만 아니라 인증 로직까지 실제로 확인할 수 있었다.

### ⑥ Vercel Deployment Protection

Preview 배포를 진행했을 때 Vercel의 Deployment Protection이 활성화되어 있었다.

따라서 Preview URL에 일반적인 curl 요청을 보내면 인증이 필요한 상태였다.

이때 Vercel CLI의 `vercel curl`을 활용했다.

```powershell
vercel curl https://safesharing-deeo3ugbn-soar-icarus.vercel.app/api/upload-go
```

이 명령어는 프로젝트에 설정된 Deployment Protection 우회 정보를 사용해 테스트 요청을 보낼 수 있었다.

단, 이 방법으로 요청이 성공했다고 해서 해당 URL이 누구에게나 공개되어 있다는 뜻은 아니다.

### ⑦ GitHub에 올릴 파일 정리

마지막에는 GitHub에 올릴 파일을 정리하는 과정에서도 시행착오가 있었다.

특히 업로드된 파일과 인증 키가 저장소에 포함되지 않도록 `.gitignore`를 수정했다.

```gitignore
.env
.env*
.vercel
node_modules/
upload-key.txt

# Uploaded files
data/uploads/*
!data/uploads/.gitkeep
```

`data/uploads/` 안에 있는 실제 업로드 파일은 제외하고 `.gitkeep`만 유지하도록 했다.

또한 테스트용 `test-large.txt`, `test.exe`, 임시 API 파일인 `ping.mjs` 등을 정리했다.

최종적으로 필요한 파일만 Git에 추가한 뒤 다음 명령어로 변경 사항을 검사했다.

```powershell
git diff --cached --check
```

아무런 출력이 없음을 확인한 후 커밋과 푸시를 진행했다.

```powershell
git commit -m "Add secure file uploads with Vercel Blob"
git push origin main
```

---

## 8. 테스트 결과

Preview 환경에서 기능을 테스트한 뒤 Production 배포까지 진행했다.

| 테스트 항목 | 결과 |
|---|---|
| 정상 파일 업로드 | 성공 |
| 공유 링크 생성 | 성공 |
| 다른 브라우저에서 다운로드 | 성공 |
| 잘못된 API Key | 차단 확인 |
| 허용되지 않은 `.exe` 파일 | 브라우저에서 차단 |
| 서버 측 `.exe` 확장자 검사 | 차단 확인 |
| 10MB 초과 파일 | 브라우저에서 차단 |
| API Key를 통한 Blob 토큰 발급 | 성공 |
| 서버 측 10MB 제한 | 코드 및 토큰 옵션 설정 확인 |
| MIME 타입 제한 | 허용 목록 설정 확인 |

여기서 구분해야 할 부분도 있다.

서버 측 확장자 검사는 잘못된 확장자를 직접 전달해 실제 차단되는 것까지 확인했다.

반면 서버 측 10MB 제한은 업로드 토큰 옵션에 설정된 것을 확인했지만, 실제로 10MB를 초과하는 파일을 Blob에 업로드해 차단되는지까지 검증하지는 않았다.

MIME 타입 역시 허용 목록이 설정된 것은 확인했지만, 허용되지 않은 MIME 타입으로 실제 업로드를 시도해 차단되는지까지 테스트하지는 않았다.

따라서 이 두 항목은 추가 검증이 필요한 상태다.

---

## 9. 최종 배포

모든 주요 기능과 코드 정리를 마친 뒤 GitHub에 코드를 저장했다.

이후 Vercel에서 Production 배포를 진행했다.

```powershell
vercel --prod
```

배포 결과는 다음과 같았다.

```text
Vercel CLI 68.5.0

Inspect
https://vercel.com/soar-icarus/safesharing/4q9TTCWDzRNCWrw8rF6Cip5LHFk4

Production
https://safesharing-kk9e0vhk8-soar-icarus.vercel.app

Aliased
https://safesharing.vercel.app

Ready
```

마지막으로 Production API에 GET 요청을 보내 정상적으로 다음 응답을 받는 것까지 확인했다.

```json
{
    "error": "Method Not Allowed"
}
```

최종 서비스 주소는 다음과 같다.

**https://safesharing.vercel.app/**

---

## 10. 프로젝트를 진행하며 배운 점

이번 프로젝트를 진행하면서 가장 크게 느낀 점은 개발은 코드를 작성하는 것으로 끝나지 않는다는 것이다.

처음에는 Go 서버에서 파일을 받고 로컬에 저장하는 간단한 구조였지만, 실제 배포를 진행하면서 서버리스 환경의 특성, 외부 저장소, 환경변수, 인증, API 요청 형식 등 고려해야 할 부분이 계속 늘어났다.

특히 다음 내용을 직접 경험할 수 있었다.

1. 로컬 환경과 배포 환경은 다르며, 배포 환경의 제약을 고려해 구조를 설계해야 한다.
2. 서버리스 환경에서는 파일 저장소를 별도로 구성해야 한다.
3. API Key와 같은 민감한 정보는 소스 코드에 직접 작성하지 않고 환경변수로 관리해야 한다.
4. 브라우저에서 검증하는 것만으로는 충분하지 않으며 서버 측 검증도 필요하다.
5. API를 테스트할 때 요청 형식과 인증 상태를 정확하게 구분해야 한다.
6. GitHub에 코드를 올릴 때 실제 사용자 파일과 인증 정보가 포함되지 않도록 주의해야 한다.
7. 백엔드의 인증과 권한 처리는 Go에서 담당하고, 프론트엔드의 파일 선택과 업로드 요청은 JavaScript로 처리하는 역할 분리가 중요하다는 것을 배웠다.

오류가 발생했을 때 무작정 코드를 수정하기보다 응답 메시지를 읽고, 어느 단계에서 문제가 발생했는지 하나씩 확인하는 과정도 중요했다.

---

## 11. 앞으로의 개선 방향

현재 SafeShare는 파일 업로드, 공유 링크 생성, 다운로드, 업로드 인증 기능을 갖춘 첫 번째 배포 버전이다.

향후 개선할 수 있는 항목은 다음과 같다.

- 업로드 파일 자동 만료 및 삭제
- 업로드 횟수 제한 및 요청 제한
- 악성 파일 검사
- 파일별 다운로드 통계
- 저장 공간 및 사용량 모니터링
- 실제 서버 측 파일 크기 및 MIME 타입 차단 테스트
- 사용자별 파일 관리 기능

이번 프로젝트는 Go를 활용한 백엔드 개발에서 시작해 JavaScript 기반 프론트엔드와 외부 스토리지 서비스를 연동하고 실제 웹 서비스로 배포하는 과정까지 경험했다는 점에서 의미가 있었다.

단순히 기능을 구현하는 것에서 끝나지 않고, 실제 서비스 환경에서 발생하는 문제를 해결하며 개발 경험을 넓힐 수 있었다.