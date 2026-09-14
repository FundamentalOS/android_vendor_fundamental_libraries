# vendor/fundamental/libraries

Shared third-party prebuilt libraries for FundamentalOS apps that AOSP does not
carry (Koin, Ktor, Compose Multiplatform facades, kotlinx-datetime/io, Haze,
osmdroid, and their transitive dependencies).

Each Maven artifact is vendored once here as a Soong prebuilt
(android_library_import / java_import) and shared, rather than copied into every
app libs/ directory. Visibility is restricted: to use these from another
FundamentalOS app, add its Soong package to default_visibility in Android.bp.

Regenerate the module bodies from an app :app:generateBp output.
