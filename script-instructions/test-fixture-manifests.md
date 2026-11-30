# Build-script test fixtures

Gradle build scripts in the manifest corpus. Data, not tools: `tests/repo-intel/fixtures/manifests.ground-truth.json` depends on them byte for byte.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## tests/repo-intel/fixtures/manifests/build.gradle

````groovy
plugins {
    id 'java-library'
}

group = 'com.acme'
version = '1.0.0'

repositories {
    mavenCentral()
}

dependencies {
    api 'com.google.code.gson:gson:2.11.0'
    implementation 'org.apache.commons:commons-collections4:4.4'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    // version string that looks like a package name (numeric-looking artifact segment)
    implementation 'org.example:lib-1.0-snapshot:1.2.3'
    testImplementation 'org.mockito:mockito-core:5.12.0'
    testImplementation 'org.assertj:assertj-core:3.26.0'
}
````

## tests/repo-intel/fixtures/manifests/build.gradle.kts

````kotlin
plugins {
    `java-library`
}

group = "com.acme"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    api("io.ktor:ktor-client-core:2.3.12")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.8.1")
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    // version-looking name trap reused as coordinate-style string
    implementation("com.acme:widget-2.0.0-rc1:0.9.1")
    testImplementation("io.kotest:kotest-runner-junit5:5.9.1")
    testImplementation("io.mockk:mockk:1.13.11")
}
````
