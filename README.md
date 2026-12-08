# Fluffy Love OOC — GitHub Pages 설정

## 1. 저장소 만들기 (처음 한 번)
1. GitHub에서 New repository → 이름 예: `fluffy-ooc`, **Public**
2. "Add a README file" 체크 후 생성 (빈 저장소면 게시가 안 돼요)
3. `index.html` 파일을 저장소에 업로드 (Add file → Upload files → Commit)
4. Settings → Pages → Source: **Deploy from a branch**, Branch: **main / (root)** → Save
5. 1~2분 뒤 `https://계정.github.io/fluffy-ooc/` 접속 확인

## 2. 토큰 만들기 (처음 한 번)
1. GitHub 오른쪽 위 프로필 → Settings → Developer settings
   → Personal access tokens → **Fine-grained tokens** → Generate new token
2. Repository access: **Only select repositories** → `fluffy-ooc` 하나만 선택
3. Permissions → Repository permissions → **Contents: Read and write**
4. 생성된 `github_pat_…` 토큰 복사

## 3. 사이트에서 게시
1. 사이트 접속 → 접시 오른쪽 작은 칸에 호스트 키 입력 → 초록 체크
2. 다람쥐(OOC 목록) → "GitHub 게시 설정" 열기
   → 계정·저장소는 자동으로 채워져요. 토큰 붙여넣고 "설정 저장"
3. OOC 쓰고 저장 → **GitHub에 게시**
4. 1~2분 뒤 반영. OOC별 링크: `https://계정.github.io/fluffy-ooc/ooc/번호/`

## 게시할 때 저장소에 생기는 것
- `index.html` : 사이트 + OOC 목록
- `ooc/번호/index.html` : OOC별 공유 링크 (카톡·디코 미리보기용, 열면 해당 OOC로 이동)
- `img/…` : 업로드한 미리보기 이미지
- 지운 OOC의 링크·이미지는 다음 게시 때 같이 정리돼요

## 참고
- 토큰은 이 사이트를 연 **내 브라우저에만** 저장되고, 게시되는 HTML에는 들어가지 않아요.
  공용 PC라면 "토큰 지우기"를 눌러 주세요.
- 호스트 키 원문도 HTML에 없어요 (검증용 해시만 있음).
- 게시 전까지 변경 내용은 내 브라우저에만 임시 저장돼요.
- "백업 내려받기"는 지금 상태 그대로의 index.html을 PC에 저장해요.
