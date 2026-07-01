# terms

42테이프 완전한 프라이버시를 위한 고보안 클라우드 스토리지

42Tape 서비스 이용약관, 개인정보처리방침, 환불 및 결제 정책, 공지사항을 제공하는 GitHub Pages/Jekyll 사이트입니다.

## 로컬 개발 환경

이 프로젝트는 GitHub Pages와 동일한 Jekyll 기반으로 동작합니다. 로컬에서는 `rbenv`로 Ruby 버전을 맞춘 뒤 실행합니다.

### rbenv 설정

```bash
brew install rbenv ruby-build
echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc
source ~/.zshrc
```

프로젝트 Ruby 버전 설치 및 적용:

```bash
rbenv install 3.2.9
rbenv local 3.2.9
rbenv rehash
ruby -v
```

`ruby -v`가 `3.2.9`로 표시되면 정상입니다.

### 의존성 설치

```bash
bundle install
```

### 로컬 서버 실행

GitHub Pages 메타데이터 플러그인이 로컬에서 저장소명을 요구할 수 있으므로 `PAGES_REPO_NWO`를 함께 지정합니다.

```bash
PAGES_REPO_NWO=42Tape/terms bundle exec jekyll serve
```

브라우저에서 아래 주소로 확인합니다.

```text
http://127.0.0.1:4000
```

`_config.yml` 변경, 컬렉션 설정 변경, `_includes` 추가 후에는 Jekyll 서버를 재시작해야 합니다.

## 공지사항 추가

공지사항은 `_notices/` 디렉터리에 Markdown 파일로 추가합니다.

```markdown
---
title: 서비스 점검 안내
date: 2026-07-01
notice_date: 2026-07-03
---

공지 내용을 작성합니다.
```

- `date`: Jekyll이 페이지를 생성할 기준 게시일입니다. 미래 날짜로 설정하면 로컬/배포에서 생성되지 않을 수 있습니다.
- `notice_date`: 공지 목록에 표시할 날짜입니다.
