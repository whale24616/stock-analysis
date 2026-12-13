# 프로젝트 지침: 해설 영상 시리즈 제작

이 폴더는 「드론 전쟁 해부」(Drone War Decoded, EP01–10)를 만든 방식 그대로, **새 주제의 한국어 해설 영상 시리즈**를 만드는 작업 폴더입니다.
Claude는 세션을 시작하면 이 파일을 먼저 읽고, 아래 원칙과 순서를 따릅니다.

- 자세한 설명서: https://github.com/whale24616/stock-analysis/blob/claude/compassionate-heisenberg-6ezkma/VIDEO_PLAYBOOK.md
- 이 파일과 설명서가 다르면 이 파일이 우선입니다.

---

## 0. 시리즈 정보 (새 주제가 정해지면 여기를 채울 것)

- 시리즈 이름(KO/EN):
- 주제·대상 시청자:
- 편 수, 편당 길이: 기본 약 8분
- 추가 원칙: 예) 인물 모습, 다루지 말 세부 정보
- 작업 저장소·브랜치:

---

## 1. 영상 형식

- 한국어 내레이션 교육용 해설, 1920×1080, 24fps, 편당 약 8분.
- **연필 그림(P 장면):** AI 생성 흑백 연필화에 천천히 줌·팬 효과.
- **선화 장면(L 장면):** 코드로 그린 도표, 지도, 아이콘 애니메이션.
- **글자:**
  - 화면 라벨: 영어 대문자
  - 자막: 한국어, Gmarket Sans Bold, 한 줄 최대 26자
- **출처:** 오른쪽 아래 작은 글씨(`SOURCE: …`)로 표시.
- **역할 분담:**
  - 사용자: ElevenLabs로 내레이션을 녹음해 GitHub에 올림
  - Claude: 기획, 대본, 사실 확인, 그림, 장면, 렌더링, 업로드, 유튜브 제목·설명·섬네일

---

## 2. 반드시 지킬 원칙

**돈과 개인정보**
1. **결제·구매·자동 충전·개인정보 연결은 절대 하지 않는다.** Higgsfield는 생성 용도로만 쓴다.
   - 크레딧이 0이거나 "Requires basic plan" 오류가 나면 멈추고 알린다.
   - 그다음 기존 그림 재사용과 선화 장면으로 대체한다.
2. **크레딧을 쓰기 전에 예상치를 먼저 말한다.** 그림 1장(`gpt_image_2_5`)은 0.25크레딧.

**저장소**
3. **영상·zip 같은 큰 파일은 GitHub에 커밋하지 않는다.** 오디오 mp3는 괜찮다. 영상은 Higgsfield 라이브러리에 올린다.

**사실과 출처**
4. **모든 사실은 확인하고 출처를 화면에 표시한다.**
   - 한쪽 발표: `CLAIM`
   - 독립 확인 없는 보도: `REPORTED`, `NOT VERIFIED`
   - 개발사 발표: `MAKER CLAIM`
   - 단순 계산: `CALCULATION · ILLUSTRATIVE`
   - 과장돼 보이는 숫자는 원출처까지 확인하고, 결과를 사용자에게 먼저 알린다.
5. **위험한 세부 정보는 다루지 않는다.** 무기 제작·설정·유도 방식 등. 원리와 공개 보도("○○에 따르면")는 괜찮다.

**대본 구조**
6. **"이번 편이 마지막일 수 있다"는 기준으로 쓴다.**
   - 대본 중간에 다음 편 예고를 넣지 않는다.
   - 다음 편 소개는 마지막 문장 하나에만 넣고 "…함께 살펴 보시죠"로 끝낸다.
   - 구독 요청은 넣지 않는다.
   - 앞 편 언급("3편에서 본")은 괜찮다.
   - 앞 편에서 쓴 인용·수치는 다시 쓰지 않는다.

**그림**
7. **인물 모습과 장비·건물을 정확히 그린다.**
   - 엉뚱한 나라 랜드마크, 잘못된 기체 모양이 보이면 다시 만든다.
   - **그림은 반드시 직접 보고 확인한다.**

**오디오**
8. **녹음된 말 속도와 쉼(약 0.5초)을 그대로 둔다.**
   - 클릭음과 꼬리 잡음은 없앤다.
   - 실제 음절은 절대 자르지 않는다.

**자막**
9. **줄바꿈 규칙:**
   - 한 글자 앞꾸밈말(한·두·세·새·첫·큰·약·서·더·잘)은 다음 줄로 넘긴다.
   - 의존명사(수·데·번·것·때·대·배)는 앞말과 붙인다.
   - 이름, 단위가 붙은 숫자, 붙어 다니는 말은 가르지 않는다.

**소통**
10. **GitHub에 올리면 링크를 준다.** 오디오 업로드 링크도 매번 준다.
    - 형식: `https://github.com/<owner>/<repo>/upload/<branch>/<series>/deliverables`
11. **"결과/의견을 먼저 보여줘"라고 하면, 고치기 전에 분석과 제안부터 보여준다.**
12. **완성된 편은 사용자가 요청할 때만 손댄다.**
13. **보고는 한국어로**, 짧은 단락과 목록으로 한다. 큰 작업 중에는 지금 하는 일을 한 줄로 알린다.

---

## 3. 처음 준비 (폴더가 비어 있을 때)

렌더 엔진과 도구는 드론 시리즈 저장소에 있습니다. 새 폴더로 복사해서 씁니다.

```bash
# 1) 엔진 가져오기
git clone -q --depth 1 -b claude/compassionate-heisenberg-6ezkma https://github.com/whale24616/stock-analysis.git /tmp/src
mkdir -p <series>/{narration_ko,narration_en,deliverables/youtube,tools}
cp -r /tmp/src/drone-series/ep01_v2 <series>/ep01_v2         # 엔진 (폴더 이름 ep01_v2 유지: 섬네일 스크립트가 이 이름을 씀)
cp /tmp/src/drone-series/tools/{make_thumbnails.py,audio_check.py,scene_check.py} <series>/tools/
cp /tmp/src/VIDEO_PLAYBOOK.md ./
# 2) 드론 시리즈 전용 파일 정리 (엔진·공용 장면은 남김)
cd <series>/ep01_v2 && rm -rf img out *.mp3 timing_*.json shots_ep*.py && echo '{}' > images.json
```

- **엔진 폴더 이름은 `ep01_v2` 그대로 둔다.** `tools/make_thumbnails.py`가 `../ep01_v2`를 찾는다.
- **`import render`는 1편 한국어·영어 대본이 생긴 뒤에야 된다.** 대본(`narration_ko/EP01_*_Narration_KO.txt`, `narration_en/EP01_*_Narration_EN.txt`)을 먼저 만든다.
- **공용 장면 파일은 지우지 않는다.** `scenes.py`, `scenes_ep0N.py`의 아이콘·도구 함수는 새 장면에서 import해서 다시 쓸 수 있다.
- 시리즈 이름("DRONE WAR DECODED")을 바꾼다: `scenes.py`의 `title_card`·`end_card`, 섬네일의 "드론 전쟁 해부".
- 대본 파일 이름 규칙은 그대로 쓴다: `narration_ko/EP01_<Slug>_Narration_KO.txt`, 한 줄에 한 문장, 단락 사이는 빈 줄.
- 엔진의 `render.py`는 대본을 `../narration_ko/`와 `../narration_en/`에서 찾는다. 엔진 폴더와 대본 폴더를 같은 상위 폴더에 둔다.

---

## 4. 한 편 만드는 순서 (요약)

### 1) 기획
- 시리즈 전체 계획을 `SERIES_PLAN.md`로 쓴다: 편 제목 KO/EN, 여는 장면, 내용, 주요 출처.
- 사용자 확정을 받는다.

### 2) 대본
- WebSearch `extended`로 최신 사실을 조사한다.
- 분량: 90–100문장, 공백 제외 약 2,900자 ≈ 8분.
  - 길이 추정: 공백 제외 글자 수 × 0.1655초 + 12초.
- 흐름:
  1. 여는 장면
  2. "오늘은 … 쉽게 풀어 보겠습니다."
  3. 본문 3–5단락
  4. 한계와 반론
  5. 정리
  6. 다음 편 한 문장

### 3) 사실 확인
- 불확실한 날짜나 근거 없는 수식어는 지운다.
- 같은 편 안에서 숫자가 서로 맞는지 확인한다.

### 4) 영어 대본과 출처표
- 영어는 1:1로 옮기고 문장 수를 확인한다.
- `epNN/sources.md`에 넣을 것: 내용 | URL | 화면 표기, "넣지 않은 것".

### 5) 자막 줄바꿈 점검
```bash
python3 -c "import render; render.LANG='ko'; [print(' | '.join(render.chunks(s))) for s in open(PATH) if s.strip()]"
```
- 잘못 갈린 곳은 `render.py`의 `KEEP_TOGETHER`에 추가한다.

### 6) 사용자에게 보고
- 대본 링크, 예상 길이, 오디오 업로드 링크를 알린다.
- 그림 장수와 예상 크레딧을 묻는다.

### 7) 그림 (Higgsfield)
- 먼저 `balance`로 크레딧을 확인한다.
- `generate_image_batch`로 **한 번에 최대 8장**, 배치는 하나씩 차례로 보낸다.
- 프롬프트 끝에 항상 붙이는 문장:
  > Monochrome graphite pencil and charcoal illustration on textured off-white paper, soft smudged shading, cinematic lighting, hand-drawn storybook documentary style, grayscale only, no color, no text, no letters, no logos, no flags.
- 결과 URL을 `images.json`에 넣는다.
- 샌드박스 `image_paths`로 묶음 이미지를 직접 보고 검토한다.

### 8) 장면 배치 `shots_epNN.py`
- 형식: `dict(at="문장 앞부분", kind=P/L, img=/scene=, ph=, src=, move=)`.
- 7번째 문장 뒤에 `dict(dur=3.2, kind=L, scene="eN_title")`, 끝에 끝 화면을 넣는다.

### 9) 선화 장면 `scenes_epNN.py`
- 함수 형식: `def eN_xxx(cv, s, T, ph=0)`.
- 오른쪽 아래(y 796–840)와 자막 영역은 비운다.
- 검사:
```bash
python3 ../tools/scene_check.py N <scratch>
```
- 오류, 출처 겹침, 묶음 이미지 직접 확인을 모두 마친다.

### 10) 섬네일
- `tools/make_thumbnails.py`에 설정을 추가한다.
- 글자를 왼쪽·오른쪽에 둔 두 버전을 보고 고른다.
- 업로드: `media_upload` → curl PUT → `media_confirm`.

### 11) 유튜브 텍스트
- `deliverables/youtube/EPNN_YouTube_KO.txt`
- 들어갈 것: 제목, 후보 2개, 섬네일, 설명, 목차(`?:??`), 안내문, 출처, 해시태그.

---

## 5. 오디오가 올라온 뒤 (요약)

### 1) 클릭 제거와 검사
```bash
ffmpeg -i raw.mp3 -af "adeclick=w=55:o=75:a=2:t=2,adeclick=w=55:o=75:a=2:t=2" -ac 1 -ar 44100 -b:a 128k EPNN_audio.mp3
python3 tools/audio_check.py clicks raw.mp3 EPNN_audio.mp3
```

### 2) Higgsfield 샌드박스 준비
- `sandbox_created: true`가 보이면 다시 준비한다:
  - 저장소 clone
  - Gmarket 글꼴 받기: `curl -sfL -o fonts/GmarketSansTTFBold.ttf https://cdn.jsdelivr.net/gh/projectnoonnu/noonfonts_2001@1.1/GmarketSansBold.woff`
  - 그림 받기: `python3 -c "import render; render.fetch_images()"`

### 3) 정렬
- `python3 align.py EPNN_audio.mp3 ko N`을 **`background: true`로** 실행한다(약 5분).
- 확인은 `sleep 55; tail -1 log`로 한다. 명령 하나는 60초를 넘기면 끊긴다.
- 결과는 `timing_EPNN_audio.json`에 `[{"start":..,"end":..}]` 형식으로 저장한다.

### 4) 잡음·속도 검사
```bash
python3 tools/audio_check.py gaps EPNN_audio.mp3 timing.json 대본.txt
```
- 문장 사이 잡음은 대부분 다음 문장이 일찍 시작한 것이다. 그 문장의 start만 고친다.

### 5) 목차 시간
- 그 장의 첫 문장 start + 3.0초(시작 무음).
- 8번째 문장부터는 제목 카드 3.2초를 더 더한다.

### 6) 렌더링
- `media_upload`로 mp4 업로드 URL을 받는다. **한 번만 쓸 수 있다.**
- `background: true, size: "xl"`로 실행한다:
```bash
render.py --ep N --jobs 8 --timing ... --audio ... --out ...
```
- 같은 명령 끝에 curl PUT을 붙인다. 끝나면 `HTTP 200` 확인 후 `media_confirm`.

### 7) 완성 영상 점검
- 무음 구간: 시작 3초, 제목 카드 3.2초, 끝 화면 외에는 없어야 한다.
- 화면 6–8장을 직접 본다.

### 8) 보고
- 영상 URL과 길이, 오디오 처리 내용, 직접 확인한 것과 고친 것을 알린다.
- 목차(붙여 넣기용 코드 블록)와 링크, 쓴 크레딧을 함께 준다.

---

## 6. 하루를 마칠 때

- 샌드박스에 남은 작업이 없는지 확인한다: `ps aux | grep -E "render.py|align.py|ffmpeg|curl"`.
- 커밋하지 않았거나 푸시하지 않은 것이 없는지 확인한 뒤 알린다.
