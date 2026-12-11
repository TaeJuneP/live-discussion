# live-discussion

링크를 공유하며 이야기를 나누는 웹 서비스입니다. 글에 URL을 넣으면 해당 페이지의 제목과 대표 이미지를 미리보기 카드로 보여 줍니다. (2020년 개인 프로젝트)

## 주요 기능
- 카카오 로그인
- 글 속 URL을 찾아 OG 태그(제목, 이미지)로 링크 미리보기 카드 생성
- 모바일과 데스크톱에 맞춘 카드 목록

## 기술 스택
TypeScript, React, styled-components, axios, Jest, React Testing Library

## 이 프로젝트에서 해 본 것
- **링크 미리보기**: 입력한 글에서 URL을 골라낸 뒤, 페이지 HTML에서 `og:title`과 `og:image`를 읽어 카드로 표시
- **Atomic Design**: atoms, molecules, organisms, pages로 컴포넌트 구조 정리
- **테스트 시작**: axios-mock-adapter로 로그인 요청을 모킹해 컴포넌트 테스트를 처음 작성

## 실행
```bash
npm install
npm start
```
