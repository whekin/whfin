# Стек и окружение: неочевидное

Ссылка из AGENTS.md. Читать перед правкой Gradle-файлов, зависимостей или SDK-уровней.
Точные версии — в `gradle/libs.versions.toml` и `gradle/wrapper/gradle-wrapper.properties`.

- AGP 9 + **built-in Kotlin** (плагин `org.jetbrains.kotlin.android` НЕ применять!
  `kotlin { compilerOptions {} }` DSL, не `android.kotlinOptions`)
- compileSdk 37, targetSdk 36, minSdk 29 (compileSdk поднят ради Material 3 1.5 и Compose 1.12,
  которые он приносит; runtime-поведение остаётся на 36 — targetSdk меняется отдельным осознанным шагом)
- Compose BOM, но **material3 закреплён на 1.5.0-alpha мимо BOM**: expressive-API
  (`MotionScheme`, `LoadingIndicator`, `ButtonShapes`) публичны только в 1.5-alpha. Из-за него
  сериализация выровнена на одну версию во ВСЕХ конфигурациях: Compose 1.12 тянет 1.7.3 через savedstate,
  Room testing — новее, а AGP резолвит тестовый classpath согласованно с основным (см. `app/build.gradle.kts`)
- Room + KSP, DataStore, Glance
