<p align="center">
  <img src="../images/cover.jpg" alt="Liluna, Android 로컬 음악 플레이어" width="100%">
</p>

<p align="center">
  <a href="../README.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <b>한국어</b>
</p>

<p align="center">
  <b>Liluna는 휴대폰에 저장한 앨범과 노래를 재생하는 Android 로컬 음악 플레이어예요.</b><br>
  광고가 없고, 어떤 데이터도 수집하지 않아요.
</p>

<p align="center">
  <a href="#다운로드">다운로드</a> · <a href="#할-수-있는-것">할 수 있는 것</a> · <a href="#할-수-없는-것">할 수 없는 것</a> · <a href="#권한과-개인정보">권한과 개인정보</a> · <a href="https://github.com/kurage-ai/Liluna/issues/new/choose">문제 알리기</a>
</p>

## 다운로드

**[Liluna-0.1.0-beta.3.apk 다운로드](https://github.com/kurage-ai/Liluna/releases/download/v0.1.0-beta.3/Liluna-0.1.0-beta.3.apk)**

지금은 공개 베타예요. 버전별 변경 사항은 [Releases](https://github.com/kurage-ai/Liluna/releases)에 있어요.

- Android 7.0 이상, 64비트(arm64) 휴대폰
- 약 29 MB
- 새 버전은 그대로 덮어 설치하면 돼요. 보관함, 재생목록, 감상 기록은 유지돼요

## 스크린샷

화면은 중국어 간체 인터페이스예요. 앱은 한국어도 지원해요.

<p align="center">
  <img src="../images/players.jpg" alt="세 가지 재생 화면" width="32%">
  <img src="../images/lyrics.jpg" alt="단어별 가사" width="32%">
  <img src="../images/pages.jpg" alt="홈, 앨범, 보관함" width="32%">
  <br><sub>세 가지 재생 화면 · 단어별 가사 · 홈, 앨범, 보관함</sub>
</p>
<p align="center">
  <img src="../images/signal-path.jpg" alt="오디오 경로" width="32%">
  <img src="../images/equalizer.jpg" alt="이퀄라이저" width="32%">
  <img src="../images/stats.jpg" alt="감상 통계" width="32%">
  <br><sub>오디오 경로 · 이퀄라이저 · 감상 통계</sub>
</p>
<p align="center">
  <img src="../images/glass.jpg" alt="리퀴드 글래스" width="32%">
  <img src="../images/light-dark.jpg" alt="라이트와 다크" width="32%">
  <img src="../images/artists.jpg" alt="아티스트 페이지" width="32%">
  <br><sub>리퀴드 글래스 · 라이트와 다크 · 아티스트 페이지</sub>
</p>

## 할 수 있는 것

**지원 형식**

- 무손실: FLAC, ALAC, WAV, AIFF
- DSD: DSF, DFF, SACD ISO
- 손실: MP3, AAC, OGG, OPUS

DSD는 88.2 또는 176.4 kHz PCM으로 변환해 재생해요. DST로 압축된 DFF와 SACD 이미지는 아직 재생할 수 없어요.

**재생 화면과 가사**

- 세 가지 재생 화면: 기본, 몰입형, 회전하는 레코드. 배경색은 커버에서 가져와요
- 가사가 단어별로 강조되고 번역도 표시돼요. 줄 단위 시간만 있는 .lrc는 줄 전체가 강조돼요
- 가사 한 줄을 누르면 그 부분부터 재생돼요. 가사가 빠르거나 느리면 곡마다 조정할 수 있어요

**사운드**

- 10밴드 이퀄라이저, ±12 dB. 곡선을 직접 끌거나 프리셋을 고를 수 있어요
- 오디오 경로: 재생 중인 곡이 어떤 처리를 거쳤는지, 시스템이 샘플레이트를 변환했는지 보여줘요
- ReplayGain 음량 맞추기, 곡별 또는 앨범별
- 갭리스 재생, 페이드, 음높이를 유지하는 속도 조절, 취침 타이머

**보관함**

- 앨범과 아티스트별로 자동 정리하고, 협업곡은 각 아티스트에 모두 표시돼요
- 중국어 제목은 병음 첫 글자로도 찾을 수 있어요
- 곡명과 앨범명 편집, 커버 교체, 보고 싶지 않은 폴더 제외
- M3U 재생목록 가져오기와 내보내기. 재생목록, 기록, 설정은 매주 자동으로 백업돼요
- 오늘, 7일, 이번 달, 올해, 전체 기간의 감상 통계

인터페이스는 중국어 간체, 중국어 번체, 영어, 일본어, 한국어를 지원해요.

## 할 수 없는 것

- 온라인 음원이 없어요. 음악을 검색하거나 내려받을 수 없고, 휴대폰에 있는 파일만 재생해요
- 가사를 인터넷에서 찾지 않아요. 내장 가사와 같은 이름의 .lrc 파일을 읽어요
- APE, WV, CUE 시트는 지원하지 않아요
- 폴더별 보기가 없어요

## 권한과 개인정보

| 권한 | 용도 | 필수 |
|---|---|---|
| 음악 및 오디오 | 휴대폰의 음악 스캔과 재생 | 예 |
| 모든 파일 접근 | .lrc 가사와 SACD 이미지 읽기, 수정한 곡 정보를 파일에 저장 | 아니요 |
| 알림 | 알림창과 잠금 화면에 재생 컨트롤 표시 | 아니요 |
| 백그라운드 제한 없음 | 화면이 잠긴 뒤 시스템이 재생을 멈추지 않게 함 | 아니요 |
| 다른 앱 위에 표시 | 플로팅 가사 표시(켤 때만 필요) | 아니요 |

인터넷은 아티스트 사진을 찾을 때만 사용해요(Apple Music, NetEase Cloud Music, Deezer). 아티스트 이름만 전송하며 설정에서 끌 수 있어요. 감상 기록은 휴대폰에만 저장돼요.

## 피드백

베타 버전이라 아직 발견하지 못한 문제가 있을 거예요. 문제를 발견하면 [여기에 알려 주세요](https://github.com/kurage-ai/Liluna/issues/new/choose). 기종과 Android 버전을 함께 적어 주시면 훨씬 빨리 찾을 수 있어요.

여기에 올린 내용은 누구나 볼 수 있으니 전화번호나 이메일 같은 개인정보는 적지 말아 주세요.

## 이 저장소에 대해

여기에는 설명과 설치 파일만 있어요. Liluna의 소스 코드는 공개하지 않아요. 사용한 타사 구성 요소는 앱의 「정보 › 타사 라이선스」에서 볼 수 있어요.

스크린샷에 나오는 앨범 커버와 아티스트 사진의 권리는 각 소유자에게 있어요.

디자인·제작 · 海月藍, Claude
