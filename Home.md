Welcome to the Packin wiki!

# Usage

Public builds of Packin can be found on the [Modrinth](https://modrinth.com/mod/packin) page.

To use Packin as a dependency you can find the artefact on our [public Maven repository](https://maven.mcbrawls.net/#/releases/net/mcbrawls/packin).

`build.gradle`
```gradle
repositories {
    maven {
        name = "MC Brawls Maven"
        url  = "https://maven.mcbrawls.net/releases/"
    }
}

dependencies {
    include modImplementation ("net.mcbrawls:packin:$packin_version")
}
```

`gradle.properties`
```properties
packin_version=0.3.5
```

# Getting Started

To get started, [click here.](https://github.com/mcbrawls/packin/wiki/Getting-Started)
