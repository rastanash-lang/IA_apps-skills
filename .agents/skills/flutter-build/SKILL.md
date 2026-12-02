## CI/CD Android Release (GitHub Actions)

* Quando o repositório não versiona `android/`, gere a estrutura na hora do build com `flutter create . --platforms=android --org <seu.org>` e remova `test/widget_test.dart` se o projeto não tiver testes próprios.
* Rode `flutter pub get` antes de alterar arquivos Gradle para que os subprojetos dos plugins existam.
* Garanta `compileSdk` e `targetSdk` em `36` (ou superior exigido pelos plugins), habilite `coreLibraryDesugaring` e adicione permissões/`receivers` de notificação no `AndroidManifest.xml`.
* Nos subprojetos (`subprojects`), aplique `compileSdk` verificando se o projeto já foi avaliado para evitar `Cannot run Project.afterEvaluate(Action) when the project is already evaluated`.
* Evite aspas triplas complexas inline no YAML: prefira chamar um script Python (como `scripts/configure_android_build.py`).
