# Neo rhythm

파헬벨의 카논에 맞춰 빛나는 육각 음표를 치는 웹 리듬게임입니다. 빌드 과정 없이 `index.html` 하나로 동작합니다.

## 실행
`index.html`을 브라우저로 열면 됩니다.

## 조작
- 바깥 육각형이 음표에 닿을 때 클릭하거나 터치합니다.
- 빠른 구간은 Z, X 키를 번갈아 누릅니다. 위치와 상관없이 다음 음표를 칩니다.
- 곡 선택, 곡 속도(0.75~1.5배), 난이도: 쉬움 / 보통 / 악보 그대로
- 놓치면 체력이 줄고, 0이 되면 게임 오버입니다. 결과 화면에서 완벽·빠름·느림·놓침 수를 확인합니다.
- 소리와 입력이 어긋나면 시작 화면의 판정 보정을 조절합니다.
- MP3, WAV, MIDI 파일을 넣어 연주할 수도 있습니다.

## GitHub Pages로 공개하기
1. 저장소의 Settings → Pages로 들어갑니다.
2. Source를 "Deploy from a branch", 브랜치를 `main` / `(root)`로 저장합니다.
3. 잠시 뒤 `https://<사용자명>.github.io/<저장소명>/`에서 열립니다.

## 악보 출처
Canon per 3 Violini e Basso, Johann Pachelbel. Mutopia Project (Mutopia-2015/09/02-2047), Michael Fischer v. Mollard 편집, CC BY 4.0.
https://www.mutopiaproject.org/cgibin/piece-info.cgi?id=2047
https://creativecommons.org/licenses/by/4.0/

게임용으로 악보 표기를 옮겨 담고, 음색과 빠르기를 정했습니다.

## 수록곡
- 파헬벨: 카논 (Mutopia Project, CC BY 4.0)
- 리스트: 라 캄파넬라 (Noctave edition, CC0 1.0, PDF에서 음을 자동 추출. 일부 리듬은 근사값)
  - https://noctavepiano.com/partitions/liszt-la-campanella/
- 베토벤: 월광 소나타 1악장 (Mutopia Project, Chris Sawer · Stewart Holmes, CC BY-SA 2.5)
  - https://www.mutopiaproject.org/cgibin/piece-info.cgi?id=276
  - https://creativecommons.org/licenses/by-sa/2.5/
  - 게임용으로 LilyPond 표기를 옮겨 담았고, 이 음 데이터(`MOON`)도 같은 라이선스를 따릅니다.
- 베토벤: 월광 소나타 3악장 (Mutopia Project, Chris Sawer · Stewart Holmes, CC BY-SA 2.5)
  - https://rolls.orchestrion.app/s/beethoven-moonlight-sonata-3/ (lilyport로 변환한 MusicXML)
  - https://creativecommons.org/licenses/by-sa/2.5/
  - 반복을 펼치고 트릴·꾸밈음을 음으로 풀어 옮겼으며, 이 음 데이터(`MOON3`)도 같은 라이선스를 따릅니다.
