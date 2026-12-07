# Quarto Book + GitHub Pages 배포 가이드 (Pixi)

Quarto book을 Pixi로 관리하고 GitHub Pages로 배포하기 위한 핵심 규칙입니다.

## 1. 환경 준비

```bash
pixi install
```

## 2. 로컬 검증 및 빌드

변경 후 푸시 전, 항상 구조와 렌더링을 확인합니다.

- `_quarto.yml`의 `project`/`book` 설정 및 `chapters` 목록과 실제 `.qmd` 파일 일치 여부 확인
- `index.qmd` 존재 및 이미지 경로 확인
- 로컬 렌더링 테스트:

```bash
pixi run quarto render
```

## 3. 배포

- 최초 1회(로컬): GitHub Actions 자동 배포를 위해 첫 푸시 전에 반드시 로컬에서 한 번 실행합니다. (`gh-pages` 브랜치 및 `_publish.yml` 생성)

```bash
pixi run quarto publish gh-pages
```

- 이후(자동): `main` 브랜치에 푸시하면 `.github/workflows/`의 GitHub Actions 워크플로가 자동으로 빌드 및 `gh-pages` 배포를 수행합니다.
- 문제 발생 시: `gh-pages` 브랜치 갱신 여부와 GitHub Actions의 `quarto publish gh-pages` 로그를 확인합니다.
