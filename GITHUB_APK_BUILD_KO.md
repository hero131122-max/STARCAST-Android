# STARCAST APK 빌드 (GitHub Actions)

## GitHub에서 하는 방법 (휴대폰 가능)

1. GitHub에서 새 저장소(repository)를 만듭니다. 예: `STARCAST-Android`
2. 이 ZIP을 압축 해제합니다.
3. 압축 해제한 `STARCAST_Android` 폴더 **안의 파일과 폴더 전체**를 저장소 최상위에 업로드합니다.
   - `app`, `.github`, `build.gradle`, `settings.gradle`, `gradle.properties`가 저장소 첫 화면에 보여야 합니다.
   - `.github/workflows/build-apk.yml`도 반드시 업로드해야 합니다.
4. 저장소의 **Actions** 탭으로 이동합니다.
5. `Build STARCAST APK` 작업을 선택하고 **Run workflow**를 누릅니다.
   - `main` 브랜치에 파일을 처음 올리면 자동으로 빌드가 시작될 수도 있습니다.
6. 작업이 끝나면 초록색 체크 표시가 뜹니다.
7. 완료된 작업 페이지 아래 **Artifacts**에서 `STARCAST-debug-apk`를 다운로드합니다.
8. 다운로드한 ZIP을 압축 해제하면 `app-debug.apk`가 있습니다. 이를 안드로이드 기기에 설치합니다.

## 참고
- GitHub Actions가 클라우드에서 APK를 빌드하므로 PC가 없어도 됩니다.
- APK는 테스트용 debug 빌드입니다. Google Play 배포용 서명 APK/AAB와는 다릅니다.
- 첫 빌드는 SDK 및 Gradle 의존성 다운로드 때문에 시간이 걸릴 수 있습니다.
- Actions 사용 가능 여부와 무료 사용량은 GitHub 계정/저장소 설정에 따릅니다.
