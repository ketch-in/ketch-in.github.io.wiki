# public

## manifest.json

- 익스텐션 정보를 담고 있습니다.

## popup.html

- popup 페이지 정보를 표시합니다.

## socket.io

- [https://socket.io/]

# src

## background.ts

- 크롬 익스텐션에서 엔진 부분을 담당합니다.
- 직접적인 돔 접근은 불가능합니다.
- 페이지와 소통하기 위해 postMessage를 사용합니다.

## common.ts

- background.ts, content.ts, popup.ts 에서 공통으로 사용하는 함수 모음입니다.
- 직접적인 돔 접근 코드는 없어야하며, 보통, chrome storage 접근과 같은 코드가 담겨 있습니다.

## popup.ts

- 크롬에서 익스텐션을 선택했을 때 표시되는 화면에 필요한 코드가 담겨 있습니다.
- popup 페이지 내에서 돔 조작이 가능하며, 페이지의 돔 조작은 불가능합니다.

## content.ts

- 크롬 익스텐션에서 지원하는 페이지에 접근시, 페이지에 삽입되는 코드입니다.
- 돔 조작이 가능합니다.

## server.ts

- 서버와 연동될 서버URL이 담겨 있습니다.
- background.ts에서만 사용합니다.