---
title: "SafeShare - Go"
date: 2026-12-03 22:30:00 +0900
categories: [개발]
tags: [Go, Backend, Web, HTTP, File Upload, Security, SafeShare]
---

# 파일 공유 웹 서비스 만들기

## 1. 프로젝트 소개

이번 프로젝트에서는 Go 언어를 학습하고, 이를 활용해 파일을 업로드하고 공유할 수 있는 웹 서비스를 직접 구현했다.

단순히 파일을 서버에 저장하는 기능을 만드는 것에서 끝나는 것이 아니라, 사용자가 파일을 업로드하면 고유한 식별자를 생성하고, 해당 식별자를 기반으로 다른 사람도 파일을 다운로드할 수 있는 공유 링크를 제공하는 것을 목표로 했다.

프로젝트 이름은 **SafeShare**로 정했다.

### 주요 목표

- Go 표준 라이브러리를 활용한 HTTP 서버 구축
- 파일 업로드 및 다운로드 기능 구현
- 파일 크기, 확장자, MIME 타입 검증
- 서버에서 안전한 파일명 생성 및 저장
- 공유 링크 생성
- HTML, CSS, JavaScript를 이용한 웹 UI 구현
- curl을 이용한 API 테스트

## 2. 개발 환경 및 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Backend | Go |
| HTTP Server | Go net/http |
| Frontend | HTML, CSS, JavaScript |
| 데이터 전송 | HTTP, JSON, multipart/form-data |
| API 테스트 | curl |
| 개발 환경 | Windows, VS Code |
| 버전 관리 | Git, GitHub |

이번 프로젝트에서는 별도의 웹 프레임워크를 사용하지 않고 Go의 표준 라이브러리인 `net/http`를 중심으로 개발했다.

프레임워크가 제공하는 기능에 의존하기보다는 HTTP 요청과 응답, 라우팅, 파일 처리 과정을 직접 구현하면서 백엔드의 기본적인 동작 원리를 이해하고자 했다.

## 3. 프로젝트 구조

프로젝트는 기능별 책임을 분리하는 방식으로 구성했다.

```text
safeshare/
├── cmd/
│   └── server/
│       └── main.go
│
├── data/
│   └── uploads/
│
├── internal/
│   ├── handler/
│   │   ├── upload.go
│   │   └── download.go
│   │
│   ├── service/
│   │   └── upload.go
│   │
│   └── storage/
│
├── web/
│   ├── static/
│   │   ├── style.css
│   │   └── app.js
│   │
│   └── templates/
│       └── index.html
│
├── go.mod
└── README.md
```

각 디렉터리의 역할은 다음과 같다.

- `cmd/server`: 서버 실행 및 HTTP 라우팅 설정
- `internal/handler`: HTTP 요청을 처리하는 핸들러
- `internal/service`: 파일 검증 및 저장 등 핵심 로직
- `internal/storage`: 추후 저장소 관련 기능 확장을 위한 공간
- `data/uploads`: 업로드된 파일 저장
- `web/templates`: HTML 템플릿
- `web/static`: CSS와 JavaScript 파일

특히 업로드 파일을 웹 정적 파일 디렉터리와 분리했다. 사용자가 업로드한 파일이 정적 파일 경로를 통해 직접 노출되지 않도록 하고, 다운로드 요청은 별도의 핸들러를 거치도록 설계했다.

## 4. Go HTTP 서버 구현

가장 먼저 Go의 `net/http` 패키지를 이용해 HTTP 서버를 구축했다.

```go
func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("/api/health", func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodGet {
            http.Error(w, "Method Not Allowed", http.StatusMethodNotAllowed)
            return
        }

        w.Header().Set("Content-Type", "application/json")

        json.NewEncoder(w).Encode(map[string]string{
            "status":  "ok",
            "service": "SafeShare",
        })
    })

    log.Println("SafeShare server started at http://localhost:8080")

    if err := http.ListenAndServe(":8080", mux); err != nil {
        log.Fatal(err)
    }
}
```

`http.NewServeMux()`를 통해 URL 경로별 핸들러를 등록하고, `http.ListenAndServe()`로 8080 포트에서 서버를 실행하도록 했다.

서버 상태를 확인할 수 있는 API도 추가했다.

**GET /api/health**

응답:

```json
{
  "service": "SafeShare",
  "status": "ok"
}
```

이를 통해 서버가 정상적으로 실행되고 있는지 간단하게 확인할 수 있도록 했다.

## 5. 파일 업로드 기능 구현

다음으로 가장 핵심적인 기능인 파일 업로드를 구현했다.

파일 업로드는 HTTP의 `multipart/form-data` 형식을 이용했다.

사용자가 파일을 전송하면 핸들러가 요청을 받아 파일을 읽고, 서비스 계층에서 검증한 뒤 서버의 저장 공간에 기록하는 구조다.

### 5-1. 파일 업로드 제한

초기 보안 정책은 다음과 같이 설정했다.

| 항목 | 정책 |
|---|---|
| 최대 파일 크기 | 10MB |
| 허용 확장자 | txt, pdf, png, jpg, jpeg |
| MIME 검사 | http.DetectContentType |
| 저장 파일명 | 서버에서 무작위 생성 |
| 저장 위치 | data/uploads |

파일 확장자만 검사하는 방식은 충분하지 않다.

예를 들어 실행 파일의 이름을 `.txt`로 변경하더라도 실제 파일 내용은 실행 파일일 수 있기 때문이다.

따라서 확장자와 파일 내용을 함께 검사하도록 구현했다.

### 5-2. 파일 확장자 검사

```go
var allowedTypes = map[string]string{
    ".txt":  "text/plain",
    ".pdf":  "application/pdf",
    ".png":  "image/png",
    ".jpg":  "image/jpeg",
    ".jpeg": "image/jpeg",
}
```

허용된 확장자와 기대 MIME 타입을 미리 정의했다.

```go
ext := strings.ToLower(filepath.Ext(originalName))

expectedMIME, ok := allowedTypes[ext]
if !ok {
    return nil, errors.New("unsupported file extension")
}
```

사용자가 업로드한 파일의 확장자를 확인하고 허용 목록에 없는 파일은 거부하도록 했다.

### 5-3. 파일 크기 제한 및 MIME 검사

```go
const MaxFileSize = 10 << 20
```

`10 << 20`은 10MB를 바이트 단위로 표현한 값이다.

파일을 읽을 때도 제한을 적용했다.

```go
data, err := io.ReadAll(io.LimitReader(file, MaxFileSize+1))
if err != nil {
    return nil, err
}

if len(data) > MaxFileSize {
    return nil, errors.New("file size exceeds 10MB")
}
```

이후 파일의 실제 내용을 바탕으로 MIME 타입을 추정했다.

```go
detectedMIME := http.DetectContentType(data)

if !strings.HasPrefix(detectedMIME, expectedMIME) {
    return nil, errors.New("file content does not match extension")
}
```

`http.DetectContentType()`은 파일의 앞부분을 기반으로 MIME 타입을 추정하는 Go 표준 라이브러리 기능이다.

다만 MIME 검사는 파일의 악성 여부를 완벽하게 판별하는 기능은 아니다. 실제 운영 환경에서는 추가적인 파일 검사와 보안 정책이 필요하다.

### 5-4. 무작위 파일명 생성

사용자가 업로드한 파일명을 서버의 실제 저장 경로로 직접 사용하지 않도록 했다.

```go
randomBytes := make([]byte, 16)

if _, err := rand.Read(randomBytes); err != nil {
    return nil, err
}

id := hex.EncodeToString(randomBytes)
storageName := id + ext
```

`crypto/rand`를 이용해 16바이트의 난수를 생성하고 이를 16진수 문자열로 변환했다.

이렇게 생성된 ID는 32자리의 16진수 문자열이다.

예를 들어 다음과 같은 형태다.

```text
69c4af2bc819799a6d3791ee6cc1556d
```

최종적으로 서버는 다음과 같이 파일을 저장한다.

```text
data/uploads/
└── 69c4af2bc819799a6d3791ee6cc1556d.txt
```

원본 파일명과 실제 저장 파일명을 분리해 사용자 입력에 의한 경로 조작 위험을 줄였다.

파일 생성 시에는 파일 권한도 제한했다.

```go
os.WriteFile(storagePath, data, 0600)
```

## 6. 파일 업로드 API 구현

파일 업로드 요청을 처리하는 핸들러를 별도로 작성했다.

**POST /api/upload**

```go
func UploadHandler(w http.ResponseWriter, r *http.Request) {
    if r.Method != http.MethodPost {
        http.Error(w, "Method Not Allowed", http.StatusMethodNotAllowed)
        return
    }

    r.Body = http.MaxBytesReader(w, r.Body, service.MaxFileSize+1024*1024)

    if err := r.ParseMultipartForm(service.MaxFileSize); err != nil {
        http.Error(w, "Invalid upload request or file too large", http.StatusBadRequest)
        return
    }

    file, header, err := r.FormFile("file")
    if err != nil {
        http.Error(w, "File is required", http.StatusBadRequest)
        return
    }
    defer file.Close()

    result, err := service.SaveFile(file, header.Filename)
    if err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }

    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)

    json.NewEncoder(w).Encode(result)
}
```

여기서 `http.MaxBytesReader()`를 이용해 HTTP 요청 본문 크기도 제한했다.

핸들러는 요청을 받아 서비스 계층에 전달하고, 서비스는 실제 파일 검증과 저장을 담당한다.

이렇게 역할을 분리하면 추후 데이터베이스나 다른 저장소를 연결할 때도 구조를 확장하기 편리하다.

## 7. 파일 다운로드 및 공유 링크 구현

파일 업로드 이후에는 다른 사람이 파일을 받을 수 있도록 다운로드 기능을 구현했다.

**GET /download/{id}**

파일 ID를 기반으로 저장된 파일을 검색하고, 해당 파일을 다운로드할 수 있도록 했다.

```go
func FindFile(id string) (string, error) {
    storageDir := filepath.Join("data", "uploads")

    for ext := range allowedTypes {
        filePath := filepath.Join(storageDir, id+ext)

        info, err := os.Stat(filePath)
        if err == nil && info.Mode().IsRegular() {
            return filePath, nil
        }
    }

    return "", errors.New("file not found")
}
```

다운로드 요청에서는 ID의 형식도 검사했다.

```go
var validID = regexp.MustCompile(`^[a-f0-9]{32}$`)
```

이렇게 하면 파일 경로에 임의의 문자열을 전달하는 것을 방지하고, 서버가 생성한 ID 형식만 허용할 수 있다.

파일을 응답하는 부분은 다음과 같다.

```go
w.Header().Set("X-Content-Type-Options", "nosniff")
w.Header().Set(
    "Content-Disposition",
    "attachment; filename=\""+filepath.Base(filePath)+"\"",
)

http.ServeFile(w, r, filePath)
```

`Content-Disposition`은 브라우저가 파일을 첨부파일로 다운로드하도록 설정한다.

또한 `X-Content-Type-Options: nosniff` 헤더를 추가해 브라우저의 MIME 타입 추측을 제한했다.

현재는 무작위 ID 자체를 공유 식별자로 사용하고 있다. 따라서 해당 ID를 알고 있는 사람은 파일을 다운로드할 수 있지만, 링크 만료나 별도의 사용자 인증은 아직 구현하지 않았다.

## 8. 웹 UI 구현

백엔드 기능을 구현한 다음 일반 사용자도 쉽게 이용할 수 있도록 웹 UI를 추가했다.

HTML, CSS, JavaScript를 사용해 별도의 프론트엔드 프레임워크 없이 구현했다.

### 주요 화면 구성

- 파일 드래그 앤 드롭
- 파일 선택
- 파일명과 크기 표시
- 업로드 진행률 표시
- 업로드 완료 안내
- 공유 링크 표시
- 링크 복사
- 다운로드 링크 제공

HTML은 `web/templates/index.html`, CSS는 `web/static/style.css`, JavaScript는 `web/static/app.js`에 작성했다.

### 8-1. 파일 선택 및 검증

JavaScript에서도 사용자가 잘못된 파일을 선택하지 않도록 확장자와 크기를 확인했다.

```javascript
const allowedExtensions = [".txt", ".pdf", ".png", ".jpg", ".jpeg"];
const maxFileSize = 10 * 1024 * 1024;
```

브라우저에서 먼저 검사하면 잘못된 요청을 서버에 보내기 전에 사용자에게 안내할 수 있다.

다만 클라이언트 측 검사는 우회할 수 있으므로 실제 보안 검증은 반드시 서버에서도 수행해야 한다.

### 8-2. 업로드 진행률 표시

파일 업로드에는 `XMLHttpRequest`를 이용했다.

```javascript
xhr.open("POST", "/api/upload");

xhr.upload.addEventListener("progress", (event) => {
    if (event.lengthComputable) {
        const percent = Math.round(
            (event.loaded / event.total) * 100
        );

        progressBar.style.width = percent + "%";
        progressText.textContent = percent + "%";
    }
});
```

업로드 이벤트를 통해 전송된 데이터의 양을 확인하고 진행률을 화면에 표시했다.

### 8-3. 공유 링크 생성 및 복사

서버에서 업로드가 성공하면 JSON 응답을 반환한다.

```json
{
  "id": "69c4af2bc819799a6d3791ee6cc1556d",
  "filename": "sample.txt",
  "size": 18,
  "share_url": "/download/69c4af2bc819799a6d3791ee6cc1556d"
}
```

JavaScript에서는 이 응답을 이용해 현재 웹사이트의 주소와 공유 경로를 결합했다.

```javascript
const result = JSON.parse(xhr.responseText);
const url = new URL(result.share_url, window.location.origin);

shareLink.value = url.href;
downloadLink.href = url.href;
```

최종적으로 사용자는 공유 링크를 복사해 다른 사람에게 전달할 수 있다.

## 9. 실제 동작 테스트

기능 구현 후 PowerShell에서 실제 업로드와 다운로드를 테스트했다.

### 9-1. 테스트 파일 생성

```powershell
Set-Content -Path .\sample.txt -Value "Hello SafeShare!"
```

### 9-2. curl을 이용한 파일 업로드

```powershell
curl.exe -i -X POST -F "file=@sample.txt" http://localhost:8080/api/upload
```

실제 응답:

```text
HTTP/1.1 201 Created
Content-Type: application/json

{"id":"69c4af2bc819799a6d3791ee6cc1556d","filename":"sample.txt","size":18}
```

`201 Created` 응답을 통해 파일이 정상적으로 생성되었음을 확인했다.

### 9-3. 서버 저장 확인

```powershell
Get-ChildItem .\data\uploads
```

실제 저장 결과:

```text
69c4af2bc819799a6d3791ee6cc1556d.txt
```

원본 파일명 대신 서버가 생성한 무작위 ID가 사용된 것을 확인할 수 있었다.

### 9-4. 파일 다운로드 테스트

```powershell
curl.exe -o downloaded.txt http://localhost:8080/download/69c4af2bc819799a6d3791ee6cc1556d
```

다운로드한 파일의 내용 확인:

```powershell
Get-Content .\downloaded.txt
```

결과:

```text
Hello SafeShare!
```

다운로드 과정에서도 HTTP 200 응답과 원본 파일 크기가 일치하는 것을 확인했다.

참고로 응답 헤더까지 별도로 확인하고 싶다면 다음과 같이 실행할 수 있다.

```powershell
curl.exe -D response-headers.txt -o downloaded.txt http://localhost:8080/download/69c4af2bc819799a6d3791ee6cc1556d
```

### 9-5. 웹 브라우저 테스트

마지막으로 Go 서버를 실행했다.

```powershell
go run ./cmd/server
```

브라우저에서 다음 주소로 접속했다.

```text
http://localhost:8080
```

웹 화면에서 파일을 선택하고 업로드한 뒤, 생성된 공유 링크를 통해 다운로드하는 과정까지 확인했다.

이를 통해 백엔드 API뿐 아니라 실제 사용자 관점에서의 웹 서비스 흐름도 정상적으로 동작하는 것을 확인했다.

![웹 브라우저 실제 화면](/assets/images/golang/golang1.png)

## 10. 개발하면서 배운 점

이번 프로젝트를 통해 단순히 Go 문법을 사용하는 것 이상으로 웹 백엔드가 동작하는 과정을 직접 경험할 수 있었다.

**첫째, HTTP 요청과 응답의 구조를 이해했다.**

GET과 POST의 차이, 상태 코드, JSON 응답, multipart/form-data 등의 개념을 실제 코드에 적용했다.

**둘째, 파일 업로드에는 보안 처리가 중요하다는 것을 배웠다.**

파일 확장자만 검사하는 것으로는 충분하지 않으며, 파일 크기 제한, MIME 타입 검사, 서버에서의 파일명 생성, 저장 경로 분리 등이 함께 고려되어야 한다는 점을 알게 되었다.

**셋째, 백엔드와 프론트엔드의 연결 과정을 경험했다.**

Go 서버에서 만든 API를 JavaScript의 XMLHttpRequest로 호출하고, 응답 데이터를 화면에 표시하는 과정을 구현했다.

**넷째, curl을 이용한 API 테스트의 중요성을 배웠다.**

브라우저를 사용하지 않고도 서버에 직접 요청을 보내고, 응답 상태와 데이터를 확인할 수 있었다.

## 11. 향후 개발 계획

현재 SafeShare는 기본적인 파일 업로드 및 공유 기능이 동작하는 초기 버전이다.

실제 외부 사용자가 이용할 수 있는 서비스로 발전시키기 위해 다음 기능을 추가할 계획이다.

| 구분 | 향후 개발 항목 |
|---|---|
| 보안 | 파일 검증 강화, 요청 제한, 오류 처리 개선 |
| 파일 관리 | 파일 목록, 파일 삭제 |
| 공유 기능 | 링크 만료 기간, 다운로드 횟수 제한 |
| 데이터 관리 | SQLite를 이용한 파일 메타데이터 저장 |
| 사용자 기능 | 회원가입 및 로그인 |
| 배포 | Linux 서버 또는 Raspberry Pi 배포 |
| 네트워크 | 도메인 및 HTTPS 연결 |

특히 현재는 파일 메타데이터를 데이터베이스에 저장하지 않고 있으므로, 이후 SQLite를 연동해 파일 ID, 원본 파일명, 저장 경로, 생성 시간 등의 정보를 관리할 계획이다.

또한 현재 개발 환경은 로컬 서버이기 때문에 다른 사람이 인터넷을 통해 접속하려면 실제 서버에 배포하고 네트워크 및 HTTPS 설정을 완료해야 한다.

## 마무리

SafeShare는 Go를 이용해 HTTP 서버부터 파일 업로드, 파일 검증, 저장, 다운로드, 웹 UI까지 직접 구현해 본 프로젝트다.

처음에는 간단한 파일 업로드 기능에서 시작했지만, 하나씩 기능을 추가하면서 실제 웹 서비스의 구조를 이해할 수 있었다.

앞으로도 보안과 안정성을 보완하고 실제 서버에 배포하는 과정을 진행하면서, 단순히 동작하는 프로그램을 넘어 실제로 사용할 수 있는 파일 공유 서비스로 발전시켜 나가고자 한다.
