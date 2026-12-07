# Curtain Width Calculator (커튼 원단 폭 계산기)

A tiny, dependency-free web tool that estimates how much curtain fabric a window needs.
Enter the rail width, ceiling height, pleat ratio and fabric bolt width, and it returns
the total fabric width, number of fabric panels, and finished size.

창 크기와 주름 배수로 필요한 커튼 원단 폭 수와 완성 사이즈를 계산하는 웹 도구입니다.
설치 없이 `index.html` 하나로 브라우저에서 바로 동작합니다.

## Usage
Open `index.html` in any browser, or use GitHub Pages.

## Formula
- Total fabric width = rail width × pleat ratio
- Panels = ceil(total fabric width ÷ bolt width)
- Finished height = ceiling-to-floor height − floor gap

Results are estimates. Final sizes should be confirmed by on-site measurement.

## License
MIT — maintained by DECO IN HOME Co., Ltd. (주식회사 데코인홈), Changwon, Korea.
