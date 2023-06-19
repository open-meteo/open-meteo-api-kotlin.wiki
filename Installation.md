The library is published on [jitpack.io](https://jitpack.io).

The custom domain `com.open-meteo` used as group id is an alias to `com.github.open-meteo`: both work.

_Please note that `$version` is used as the version placeholder_

## Gradle

1. Add the JitPack repository to your root build.gradle file:

```gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```

2. Add the dependency:

```gradle
dependencies {
	...
	implementation 'com.open-meteo:open-meteo-api-kotlin:$version'
}
```

3. If you get the error: `Build was configured to prefer settings repositories over project repositories but repository 'maven' was added by build file 'build.gradle'` update the `dependencyResolutionManagement` your root settings.gradle file like this:
```gradle
dependencyResolutionManagement {
    // repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS) // this threw the error
    repositoriesMode.set(RepositoriesMode.PREFER_SETTINGS) // you may also set it to PREFER_PROJECT to avoid the warning
    repositories {
        google()
        mavenCentral()
    }
}
```

## Android

1. Add the JitPack repository to your settings.gradle file:

```gradle
dependencyResolutionManagement {
	...
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```

2. Add the dependency to the app build.gradle:

```gradle
dependencies {
	...
	implementation 'com.open-meteo:open-meteo-api-kotlin:$version'
}
```

3. If you get the error: `Build was configured to prefer settings repositories over project repositories but repository 'maven' was added by build file 'build.gradle'` update the `dependencyResolutionManagement` your root settings.gradle file like this:
```gradle
dependencyResolutionManagement {
    // repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS) // this threw the error
    repositoriesMode.set(RepositoriesMode.PREFER_SETTINGS) // you may also set it to PREFER_PROJECT to avoid the warning
    repositories {
        google()
        mavenCentral()
    }
}
```

## Maven

1. Add the JitPack repository to your build file:

```xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```

2. Add the dependency:

```xml
<dependency>
	<groupId>com.open-meteo</groupId>
	<artifactId>open-meteo-api-kotlin</artifactId>
	<version>$version</version>
</dependency>
```