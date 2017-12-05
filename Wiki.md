## Material 사용 관련

### mat-icon 사용하기

1. https://material.io/icons 에서 icon 검색
1. ICON FONT 방식 중 상단 방식 사용 e.g.,`<i class="material-icons">face</i>`

_사이즈 조절은 class 추가. e.g., `class="material-icons md-18` (제공하는 최소 크기가 18px이라 `mat-body-1`과 사용 시 깨지는 문제가 있음..._

## css 사용 관련

### 전역 css font 사용하기

```
// styles.scss

$custom-typography: mat-typography-config(
  $font-family: 'Spoqa Han Sans, sans-serif',

  // 별도의 디스플레이 크기 표시용 (아직 할당이 안된 상태)
  $display-4:     mat-typography-level(112px, 1.6, 400),
  $display-3:     mat-typography-level(56px, 1.6, 400),
  $display-2:     mat-typography-level(45px, 1.6, 400),
  $display-1:     mat-typography-level(1rem, 1.6, 400),

  // headings
  $headline:      mat-typography-level(1.8rem, 1.6, 400), // .mat-h1 클래스
  $title:         mat-typography-level(1.8rem, 1.6, 700), // .mat-h2 클래스
  $subheading-2:  mat-typography-level(1.25rem, 1.6, 400), // .mat-h3 클래스
  $subheading-1:  mat-typography-level(1.25rem, 1.6, 700), // .mat-h4 클래스
  // paragraphs
  $body-2:        mat-typography-level(1.25rem, 1.6, 700), // .mat-body-2 클래스
  $body-1:        mat-typography-level(1.25rem, 1.6, 400), // .mat-body-1 클래스
  // 캡션, 버튼
  $caption:       mat-typography-level(1rem, 1.6, 300),
  $button:        mat-typography-level(1.25rem, 1.6, 500),
  // input 플레이스홀더
  $input:         mat-typography-level(1rem, 1.6, 400)
);
```
