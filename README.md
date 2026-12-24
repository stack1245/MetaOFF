# MetaOFF

사진(JPEG, PNG, WebP, HEIC/HEIF), PDF, Office 문서(`.docx`, `.xlsx`, `.pptx`)의 GPS, 촬영 기기, 작성자 메타데이터를 업로드 없이 100% 로컬에서 무손실(재인코딩 없음)로 점검·제거하는 도구입니다.

## 핵심 원칙

- **100% 로컬 처리**: 메타데이터 점검·제거 과정에서 외부 서버 업로드, 텔레메트리, 사용자 파일 전송이 전혀 없습니다.
- **무손실(재인코딩 제로)**: 이미지 픽셀과 PDF 본문·폰트·레이아웃, Office 본문·서식·미디어를 재인코딩하지 않고 그대로 보존합니다.
- **안전 실패**: 손상·암호화 파일 및 미지원 복잡 구조는 원본을 덮어쓰지 않고 오류로 안내합니다.
- **매직 바이트 판별**: 확장자가 아닌 파일 헤더로 포맷을 판별해 확장자가 잘못된 파일도 안전하게 처리합니다.

## 지원 포맷

| 포맷 | 기본 제거 항목 | 기본 보존 항목 | `--strip-all` 추가 제거 |
| --- | --- | --- | --- |
| JPEG | EXIF, XMP(Extended XMP 포함), IPTC, COM | Orientation, ICC 프로필, 색감·호환 보조 세그먼트(`APP0`, `APP11`, `APP14`, `MPF`) | Orientation, ICC 프로필 |
| PNG | `eXIf`, `tEXt`, `zTXt`, `iTXt`, `tIME` | `iCCP`, 색감·해상도 보조 청크(`pHYs`, `gAMA`, `sRGB`) | `iCCP` |
| WebP | `EXIF`, `XMP ` (`VP8X` 플래그 및 `RIFF` 크기 갱신) | `ICCP`, 알파·애니메이션 청크 | `ICCP` |
| HEIC/HEIF | 단일 이미지 `Exif`, `XMP` | 기본 이미지 데이터, 회전·색상 속성(`iprp`) | 동일 |
| PDF | `Info` 딕셔너리, 전체 `Metadata`(XMP), 증분 업데이트 잔존 이력, 주석 작성자·시각·주제, AcroForm 메타데이터, 첨부파일 설명·시각 | 본문, 레이아웃, 폰트, 주석 표시, 폼 필드 이름/값, 첨부파일 본문·크기 | 동일 |
| Office (`.docx`, `.xlsx`, `.pptx`) | `docProps/core.xml`·`app.xml` 초기화, `docProps/custom.xml` 및 관련 참조 제거 | 본문, 서식, 미디어, 나머지 문서 관계 | 동일 |

> **HEIC/HEIF 지원 범위**: 현재는 단일 이미지 구조만 안전하게 수정합니다. 멀티 이미지·`grid` 타일·썸네일/보조 이미지·시퀀스(`moov`) 등 복잡한 구조는 원본을 변경하지 않고 안전 실패 처리합니다.

## 다운로드

최신 릴리즈 파일은 [Releases](https://github.com/stack1245/MetaOFF/releases)에서 내려받을 수 있습니다.

| 플랫폼 | 유형 | 파일명 |
| --- | --- | --- |
| Windows 10/11 (x64) | 데스크톱 앱 설치 파일 (Inno Setup 6) | `metaoff-<version>-windows-x86_64-setup.exe` |
| Windows 10/11 (ARM64) | 데스크톱 앱 설치 파일 (Inno Setup 6) | `metaoff-<version>-windows-arm64-setup.exe` |
| macOS Universal (Apple Silicon + Intel) | 데스크톱 앱 디스크 이미지 | `metaoff-<version>-macos-universal.dmg` |
| Windows 10/11 (x64) | CLI | `metaoff-v<version>-windows-x86_64.zip` |
| Windows 10/11 (ARM64) | CLI | `metaoff-v<version>-windows-arm64.zip` |
| macOS Universal (Apple Silicon + Intel) | CLI | `metaoff-v<version>-macos-universal.tar.gz` |
| Linux (x64) | CLI | `metaoff-v<version>-linux-x86_64.tar.gz` |
| 전체 | SHA-256 체크섬 | `SHA256SUMS.txt` |

### 무결성 확인

```powershell
# Windows (PowerShell)
Get-FileHash .\metaoff-<version>-windows-x86_64-setup.exe -Algorithm SHA256
```

```bash
# macOS / Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## 자동 업데이트 (데스크톱 앱)

- 메타데이터 처리에는 네트워크 통신이 전혀 없으며 사용자 파일은 어떤 경우에도 외부로 전송되지 않습니다.
- 선택 기능인 **업데이트 확인**만 공식 `stack1245/MetaOFF` Releases의 최신 버전 정보와 설치 파일을 확인합니다.
- 다운로드한 설치 파일은 반드시 `SHA256SUMS.txt` 해시 검증을 통과한 뒤에만 실행(Windows 무음 설치 후 재시작)하거나 열어 교체 안내(macOS)를 표시하며, 해시가 일치하지 않으면 즉시 삭제합니다.
- 앱 상단의 **시작 시 자동 확인** 토글로 자동 확인을 켜거나 끌 수 있으며, 오프라인·확인 실패 시 앱 사용에 지장을 주지 않습니다.

## 사용 안내

### 데스크톱 앱 (Windows · macOS)

- 파일 또는 폴더를 드래그 앤 드롭하거나 선택해 추가(하위 폴더 재귀 지원, `*_clean.*`·심볼릭 링크 자동 스킵)
- 추가 즉시 자동 점검(`inspect`): 포맷, 제거 대상 항목·건수, 보존 예정 항목 표시
- 저장 방식: 사본(`_clean.*`) / 출력 폴더 지정 / 원본 덮어쓰기(확인 창 필수)
- `--strip-all` 토글(Orientation·ICC 프로필 포함 제거, 즉시 재점검)
- 처리 결과(성공 시 재검사 `0`건 확인, 실패 시 원본 무손실 + 사유) 및 출력 폴더 열기
- 상단 버전 배지, **시작 시 자동 확인** 토글, **업데이트 확인** 버튼

### CLI

```bash
# 기본: <원본이름>_clean.<확장자> 생성 (원본 보존)
metaoff photo.jpg

# 원본 덮어쓰기 (임시 파일 기록 후 원자적 교체)
metaoff --in-place photo.jpg

# 출력 폴더 지정 / 하위 폴더 재귀 처리
metaoff --out ./cleaned --recursive ./photos

# Orientation 및 ICC 프로필까지 제거
metaoff --strip-all photo.webp

# 실제 파일 변경 없이 미리보기
metaoff --dry-run ./photos --recursive

# 수정 없이 점검 (JSON 출력 지원)
metaoff inspect report.docx
metaoff inspect photo.heic --json
```

| 종료 코드 | 의미 |
| --- | --- |
| `0` | 정상 완료 |
| `1` | 오류 (인자 누락, 파일 없음, 권한 부족, 미지원 포맷 등) |
| `2` | 일부 실패 (손상/암호화 파일, 미지원 복잡 HEIC 구조, 배치 일부 실패 — 원본 무손실 유지) |

## 라이선스

Copyright (c) 2026 stack1245. All Rights Reserved.

본 소프트웨어는 비공개(Closed Source) 독점 소프트웨어입니다. 저작권자의 사전 서면 허가 없이 복제, 수정, 재배포, 역공학을 할 수 없습니다.
