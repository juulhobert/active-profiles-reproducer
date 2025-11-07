```pwsh
./mvnw.cmd -q wrapper:wrapper "-Dmaven=3.9.11"
Push-Location ./subproject
../mvnw.cmd help:active-profiles
Pop-Location
```

```pwsh
./mvnw.cmd -q wrapper:wrapper "-Dmaven=4.0.0-rc-4"
Push-Location ./subproject
../mvnw.cmd help:active-profiles
Pop-Location
```

Maven 3.9.11 output:
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ----------< tech.juuls:active-profiles-reproducer-subproject >----------
[INFO] Building active-profiles-reproducer-subproject 1.0-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- help:3.5.1:active-profiles (default-cli) @ active-profiles-reproducer-subproject ---
[INFO] 
Active Profiles for Project 'tech.juuls:active-profiles-reproducer-subproject:jar:1.0-SNAPSHOT':

The following profiles are active:

 - active-profiles-reproducer (source: tech.juuls:active-profiles-reproducer:1.0-SNAPSHOT)
 - subproject-child (source: tech.juuls:active-profiles-reproducer-subproject:1.0-SNAPSHOT)



[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.713 s
[INFO] Finished at: 2025-11-07T15:33:12+01:00
[INFO] ------------------------------------------------------------------------
```

Maven 4.0.0-rc4 output:
```
[INFO] Scanning for projects...
[INFO] 
[INFO] -----------------------------------< tech.juuls:active-profiles-reproducer-subproject >-----------------------------------
[INFO] Building active-profiles-reproducer-subproject 1.0-SNAPSHOT
[INFO]   from pom.xml
[INFO] ---------------------------------------------------------[ jar ]----------------------------------------------------------
[INFO] 
[INFO] --- help:3.5.1:active-profiles (default-cli) @ active-profiles-reproducer-subproject ---
[INFO] 
Active Profiles for Project 'tech.juuls:active-profiles-reproducer-subproject:jar:1.0-SNAPSHOT':

The following profiles are active:

 - active-profiles-reproducer (source: tech.juuls:active-profiles-reproducer-subproject:jar:1.0-SNAPSHOT)
 - subproject-child (source: tech.juuls:active-profiles-reproducer-subproject:jar:1.0-SNAPSHOT)



[INFO] --------------------------------------------------------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] --------------------------------------------------------------------------------------------------------------------------
[INFO] Total time:  1.527 s
[INFO] Finished at: 2025-11-07T15:32:29+01:00
[INFO] --------------------------------------------------------------------------------------------------------------------------
```