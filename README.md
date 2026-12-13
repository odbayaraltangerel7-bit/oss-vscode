
# 1. 오픈소스 소프트웨어

**오픈소스 소프트웨어**는 소스코드가 공개되어
누구나 사용, 수정, 배포할 수 있는 소프트웨어이다.

- 오픈소스 라이선스: GPL, MIT, Apache
- 운영체제: Ubuntu, Fedora
- 버전 관리 도구: Git, GitHub

# 2. 리눅스

> 아래 내용은 Ubuntu 기준으로 작성되었음.

## 2.1. 명령어 종류

1. 파일 관리: `ls`, `cd`, `mkdir`, `cp`, `mv`
2. 쉘: `echo`, `export`, `history`
3. 파일 액세스 관리: `chmod`, `umask`
4. 프로세스 관리: `ps`, `jobs`, `fg`, `bg`

## 2.2. 패키지 관리

| 기능 | 명령어 |
|:---:|:---:|
| 패키지 검색 | apt search |
| 패키지 설치 | apt install |
| 패키지 업데이트 | apt update |
| 패키지 삭제 | apt remove |

# 3. GitHub

**GitHub**는 Git을 기반으로 소스코드를 관리하고
공유할 수 있는 서비스이다.

## 3.1. GitHub 활용법

### 3.1.1. 로컬 레포지토리에서 작업

- `git add .`
- `git commit -m "Update README"`
- `git push origin main`

### 3.1.2. 원격 레포지토리 변경사항 가져오기

- `git fetch origin`
- `git pull origin main`

### 3.1.3. 브랜치 및 로그 확인

- `git branch`
- `git log --oneline`
