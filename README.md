# paper-metadata-extractor

Paper Metadata Extractor
논문 PDF에서 기본 서지정보를 추출하는 개인용 MVP 웹앱입니다.

처리 필드:

논문 제목
저자: 1저자만
출판연도
저널명
설치 방법
npm install
환경변수 설정
Notion 연결은 현재 제외했습니다. 선택적으로 Crossref에 전달할 이메일만 설정할 수 있습니다.

CROSSREF_MAILTO=you@example.com
CROSSREF_MAILTO는 필수는 아니지만, Crossref는 API 사용자가 자신을 식별하는 것을 권장합니다.

실행 방법
npm run dev
브라우저에서 표시된 localhost 주소를 엽니다.

사용 흐름
PDF 파일을 선택하거나 드래그앤드롭합니다.
메타데이터 추출 버튼을 누릅니다.
DOI가 발견되면 Crossref API 결과를 우선 사용합니다.
DOI가 없거나 Crossref 조회에 실패하면 PDF 첫 페이지 텍스트 기반 fallback 결과를 보여줍니다.
미리보기 폼에서 값을 확인하고 수정합니다.
추출값 복사 버튼으로 결과를 클립보드에 복사합니다.
추출 방식
DOI 기반 Crossref 추출
PDF 전체 텍스트에서 DOI를 먼저 찾습니다.

/10\.\d{4,9}\/[-._;()/:A-Z0-9]+/i
DOI가 있으면 Crossref REST API로 아래 값을 조회합니다.

title: message.title[0]
firstAuthor: message.author[0]
publicationYear: published-print, published-online, issued 순서로 첫 연도
journalName: container-title[0]
PDF fallback 추출
DOI가 없거나 Crossref 조회가 실패하면 첫 페이지 텍스트에서 후보를 추출합니다.

제목 후보: 첫 페이지 상단부에서 가장 긴 제목형 줄
저자 후보: 제목 다음 몇 줄 중 이름처럼 보이는 값
출판연도 후보: 1900년부터 현재 연도 사이의 4자리 숫자
저널명 후보: 확실하지 않으면 빈 문자열
테스트 방법
정적 타입 검사:

npm run typecheck
프로덕션 빌드:

npm run build
수동 테스트:

DOI가 포함된 텍스트 PDF를 업로드합니다.
출처가 DOI 기반 Crossref로 표시되는지 확인합니다.
DOI가 없는 PDF를 업로드합니다.
출처가 PDF 텍스트 fallback으로 표시되는지 확인합니다.
추출값을 수정한 뒤 추출값 복사로 클립보드에 복사되는지 확인합니다.
자주 발생하는 오류와 해결 방법
PDF 파일만 업로드할 수 있습니다.
PDF가 아닌 파일을 업로드한 경우입니다. .pdf 파일을 선택해주세요.

PDF에서 추출 가능한 텍스트를 찾지 못했습니다.
스캔 이미지 PDF일 가능성이 큽니다. 이번 MVP에는 OCR이 포함되어 있지 않습니다.

DOI를 찾지 못했고 PDF 텍스트 기반 추출도 불확실합니다.
PDF 첫 페이지에서 제목, 저자, 연도 후보를 찾지 못한 경우입니다. 텍스트가 포함된 논문 PDF인지 확인해주세요.

Crossref API 조회 실패
네트워크 문제, Crossref 일시 장애, 또는 DOI 인식 문제일 수 있습니다. 이 경우 앱은 PDF 텍스트 기반 fallback 추출을 시도합니다.

구현 메모
업로드한 PDF는 서버에 영구 저장하지 않고 요청 처리 중 메모리에서만 사용합니다.
Notion 저장, PDF 원문 첨부, OAuth, 키워드/초록/요약/연구방법 추출은 현재 범위에서 제외했습니다.
