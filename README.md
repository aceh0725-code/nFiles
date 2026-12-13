# Files for Android

내부 저장소·SD 카드·USB의 파일을 관리하는 안드로이드 앱입니다. 설치 파일(APK)은 [Releases](https://github.com/aceh0725-code/Files-android/releases/latest)에서 받습니다.

## 기능

- 파일 탐색, 검색, 복사·이동(검증 후 마무리, 덮어쓰지 않음), 휴지통
- 압축: ZIP 만들기(분할, AES-256 암호), ZIP·7z·RAR·tar(gz/bz2/xz/zst) 풀기와 내부 보기
- 여러 파일 이름 일괄 변경, 저장 공간 분석, 숨김 파일 표시
- 새 버전이 올라오면 앱 안에서 알림

## 설치

- Android 10 이상
- 처음 설치할 때 "출처를 알 수 없는 앱" 설치를 허용해야 합니다.
- 파일 관리를 위해 "모든 파일 접근" 권한이 필요합니다.

## 오픈 소스 고지

RAR 풀기에는 Alexander Roshal의 **UnRAR** 소스를 사용합니다. 라이선스 조건에 따라 다음을 밝힙니다.

> UnRAR source code may be used in any software to handle RAR archives without limitations free of charge, but cannot be used to develop RAR (WinRAR) compatible archiver and to re-create RAR compression algorithm, which is proprietary. Distribution of modified UnRAR source code in separate form or as a part of other software is permitted, provided that full text of this paragraph, starting from "UnRAR source code" words, is included in license, or in documentation if license is not available, and in source code comments of resulting package.

그 밖에 AndroidX·Material Components(Apache-2.0)와 Rust 크레이트(zip, sevenz-rust2, tar, flate2, bzip2, lzma-rust2, ruzstd, ring, jni 등, 각 MIT·Apache-2.0·ISC 계열 라이선스)를 사용합니다.
