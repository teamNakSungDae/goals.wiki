# AndroidStudio

## Lombok
Android studio does not have 'enable annotation process' not like IntelliJ. Add dependencies in 'build.gradle'.
```
provided 'org.glassfish:javax.annotation:10.0-b28'
```

# IntelliJ

## Import project
### sdk directory
Use 'command + shift + g' to access '~/Library/Android/sdk' directory.
### local.properties
IntelliJ does not make local.properties automatically when import project. So, we must add this file. If you don't know what this file is, try make new project and see this file. It's a simple file that defines sdk location in your project.
