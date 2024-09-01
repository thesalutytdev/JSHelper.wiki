# About<br>
JSHelper is library, what helps you with implementing JavaScript Scripts into your java project.<br>
<br>
# Implementing<br>
1. Download latest release.
2. Create directory `libs` in root of your project.
3. Add this into `build.gradle` file:<br>
* Groovy: `dependencies {
    implementation files('libs/something_local.jar')
}`
* Kotlin: `dependencies {
    implementation(files("libs/something_local.jar"))
}`