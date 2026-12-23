# TaxBoardWatcher
## _홈텍스 등 게시판 모니터링_
### 대상
- [국세청 홈텍스 자료실][hometax]
- 기획재정부 입법 행정예고: [소득세법][moef], [조세특례제한법][moef2]
- 법제처: [소득세법][moleg], [조세특례제한법][moleg2]
- 전자관보: [소득세법][gwanbo], [조세특례제한법][gwanbo2]
- [행정안전부][mois]

### 기본 명령어
```sh
# py 실행
python TaxBoardWatcher.py

# exe파일 생성 (winotify는 스크립트 상단 import로 PyInstaller에 포함됨. 토스트가 exe에서 안 뜨면 --hidden-import winotify 추가)
# dist/data의 아이콘·로고·기본 설정과 readme.txt를 exe에 포함 (실행 시 data/에 없는 파일만 풀어 놓고, readme.txt는 exe 폴더에 최신 내용으로 생성)
pyinstaller --noconsole --onefile --name TaxBoardWatcher --add-data "dist/data/*.png;default_data" --add-data "dist/data/config.json;default_data" --add-data "dist/readme.txt;." TaxBoardWatcher.py

# 자동시작 생성 경로
C:\Users\사용자명\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
```

### 개발·테스트 실행
아래 경우는 개발·테스트 실행으로 판정합니다(`is_dev_run()`).
- `python TaxBoardWatcher.py` 로 실행
- 소스 폴더에서 빌드한 exe 실행(`dist/TaxBoardWatcher.exe`, 상위 폴더에 `TaxBoardWatcher.py` 가 있음)
- 실행 인자에 `--dev` 를 준 경우

개발·테스트 실행은
- 시작프로그램 바로가기를 바꾸지 않습니다(테스트 exe 로 자동 시작이 바뀌는 것 방지).
- 새 버전이 있어도 릴리스 exe 로 교체하지 않고 안내만 합니다.
- 중복 실행 방지를 설치본과 따로 적용해, 설치본이 실행 중이어도 함께 띄울 수 있습니다.
- `data/` 는 현재 폴더 기준이므로 실행할 폴더로 이동한 뒤 실행합니다.

```sh
# dist exe 테스트 실행
cd dist
./TaxBoardWatcher.exe
```

### 홈택스 조회
자료실 화면(UTXPPBAA31)이 목록을 불러올 때 쓰는 요청을 직접 호출합니다(크롬·Selenium 불필요, 쿠키·토큰 없이 응답).
- `POST https://hometax.go.kr/wqAction.do?actionId=ATXPPBAA001R01&screenId=UTXPPBAA31`
- 본문 JSON `{"blrdNo": "2", ..., "pageInfoVO": {"pageSize": "10", "pageNum": "1"}}`
- 응답 `intgTbbsInqrDVOList` 의 `tbbsSn`(번호)·`tbbsTtl`(제목)·`lstAltDtm`(변경일) 사용, 글 코드는 `변경일_번호`
- 조회가 막히면 브라우저 개발자 도구 네트워크 탭에서 위 요청의 본문·헤더를 다시 확인합니다.

### 검색어 추가
기재부·법제처·관보는 `KeywordBoard.keywords` 의 검색어로 각각 조회해 한 목록으로 합칩니다. 검색어를 추가할 때는 이 값만 고칩니다.
- 기준 저장을 마친 검색어는 `board_data.json` 의 `_keywords` 에 게시판별로 기록합니다. 여기에 없는 검색어로만 나온 글은 첫 조회 때 알림 없이 저장합니다.
- `_keywords` 가 없는 데이터(v5.0.7 이하)는 첫 번째 검색어만 저장된 것으로 보므로, 첫 번째 값(`소득세법`)은 바꾸지 않습니다.
- 검색어 하나라도 조회에 실패하거나 결과가 0건이면 그 게시판은 저장하지 않습니다. 세 게시판 모두 결과가 나오는 검색어인지 먼저 확인합니다.
- 관보는 `조세특례` 로 검색하면 괄호로 묶인 최근 입법예고(「조세특례제한법」 등)가 빠지므로 법 이름 전체를 씁니다.
- 홈택스는 검색어 없이 최신 10건을, 행안부는 첫 페이지를 받아 제목으로 거르며 `_keywords` 를 쓰지 않습니다.

### 배포 (자동 업데이트)
`v*` 태그를 push하면 GitHub Actions([.github/workflows/release.yml](.github/workflows/release.yml))가 exe를 빌드해 Release에 올리고,
사용자 PC의 프로그램이 최신 Release를 확인해 트레이 메뉴에서 업데이트합니다.
```sh
# 1. TaxBoardWatcher.py 의 VERSION 과 dist/readme.txt 변경 이력 수정 후 커밋
# 2. 태그 push (태그와 VERSION 숫자가 다르면 빌드가 실패함)
git tag v5.0.2
git push origin master v5.0.2
```
- Release 자산 이름은 `TaxBoardWatcher.exe` 여야 합니다(앱이 이 이름으로 찾음).
- 저장소가 public 이어야 사용자 PC가 토큰 없이 Release 를 받을 수 있습니다.

### update 내역
dist/readme.txt 를 참고 하세요.

   [hometax]: <https://hometax.go.kr/websquare/websquare.html?w2xPath=/ui/pp/index_pp.xml&tmIdx=16&tm2lIdx=1602000000&tm3lIdx=>
   [moef]: <https://www.moef.go.kr/lw/lap/TbPrvntcList.do?bbsId=MOSFBBS_000000000055&menuNo=7050300&searchCondition3=1&searchKeyword3=%EC%86%8C%EB%93%9D%EC%84%B8%EB%B2%95>
   [moef2]: <https://www.moef.go.kr/lw/lap/TbPrvntcList.do?bbsId=MOSFBBS_000000000055&menuNo=7050300&searchCondition3=1&searchKeyword3=%EC%A1%B0%EC%84%B8%ED%8A%B9%EB%A1%80%EC%A0%9C%ED%95%9C%EB%B2%95>
   [moleg]: <https://www.moleg.go.kr/lawinfo/makingList.mo?mid=a10104010000&pageCnt=10&lsClsCd=&cptOfiOrgCd=&keyField=lmNm&keyWord=%EC%86%8C%EB%93%9D%EC%84%B8%EB%B2%95&stYdFmt=&edYdFmt=>
   [moleg2]: <https://www.moleg.go.kr/lawinfo/makingList.mo?mid=a10104010000&pageCnt=10&lsClsCd=&cptOfiOrgCd=&keyField=lmNm&keyWord=%EC%A1%B0%EC%84%B8%ED%8A%B9%EB%A1%80%EC%A0%9C%ED%95%9C%EB%B2%95&stYdFmt=&edYdFmt=>
   [gwanbo]: <https://gwanbo.go.kr/user/search/searchKeyword.do?pKeyword=%EC%86%8C%EB%93%9D%EC%84%B8%EB%B2%95>
   [gwanbo2]: <https://gwanbo.go.kr/user/search/searchKeyword.do?pKeyword=%EC%A1%B0%EC%84%B8%ED%8A%B9%EB%A1%80%EC%A0%9C%ED%95%9C%EB%B2%95>
   [mois]: <https://www.mois.go.kr/frt/bbs/type001/commonSelectBoardList.do?bbsId=BBSMSTR_000000000052>
