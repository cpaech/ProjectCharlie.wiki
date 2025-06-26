Um die bestmöglichste Zusammenarbeit untereinander zu garantieren, ist hier eine Anleitung zum Worfklow, von der Idee bis zum fertigen Feature. Dies hat den positiven Nebeneffekt, dass man einen digitalen Fingerprint hinterlässt, welcher das nachvollziehen der getaenen Arbeit später erleichtert.

### 1. Am Anfang stand das Issue
Bevor überhaupt irgendeine Arbeit oder ein neues Feature angefangen wird, wird vorher ein Issue erstellt.
Dies verhindert, dass 2 Leute gleichzeitig an der selben Sache arbeiten und andere Wissen bescheid woran man gerade selber arbeitet. Hierzu im Tab Issues, ein neues Issue erstellen. 

![grafik](https://github.com/user-attachments/assets/9c3e6d67-d46b-4d65-9a53-a9dc781c02a0)

**Dann kommen eine deskriptive Überschrift und eine detaillierte Beschreibung dessen was gemacht werden muss.**

![grafik](https://github.com/user-attachments/assets/f5200ec9-b572-4f4d-ba27-b7e479cf204d)

**Wenn möglich immer auch Bilder, Code referenzen oder Links hinzufügen um den Kontext besser zu verstehen.**

![grafik](https://github.com/user-attachments/assets/91472323-b348-42bd-ac01-5d19588da7ec)

**Je nach Umfang des Issues ist es auch sinvoll, mehrere Sub-Issues dazu erstellen.**

![grafik](https://github.com/user-attachments/assets/228dc06e-a100-44b4-9f8d-c6f5196f4d3d)

**Dannach muss, dass Issue noch sinvoll gelabelt werden. Häufige Labels sind `documentation`, `good first issue`, `enhancement`.**

![grafik](https://github.com/user-attachments/assets/dcba360b-7e9c-4923-99fb-53cc48c32868)

**Sollte das Issue im Zusammenhang mit einem Milestone erstell werden, sollte dieses noch zusätzlich Verknüpft werden.** 

![grafik](https://github.com/user-attachments/assets/413591bb-23f6-4653-a7d0-751eb20c1f55)

**In diesem Issue kann dann auch "diskutiert" werden über weitere Überlegungen oder Problemlösungsansätze.**

![grafik](https://github.com/user-attachments/assets/84083c6e-f922-4003-9590-11b53230bc89)

### 2. Vom Issue zum Branch
**Wenn jetzt jemand sich vornimmt, das im Issue genannte Umzusetzen, so sollte er zuallererst, das Issue sich selbst zuweisen.** 

![grafik](https://github.com/user-attachments/assets/062e7cc7-6eb4-4a02-a50d-8f3d14c8e517)

**Dannach erstellt man im Tab Code oder im GitUI seiner Wahl einen Branch mit unkomplizierten aber beschreibenden Namen. Optional ist es möglich zu mehreren Issues einen Branch zu erstellen (nur falls wirklich sinvoll, zb. bei einem Großflächigem refactoring). Dern Name empfiehlt sich so einfach wie möglich zu halten. Als Basis ist meisten main richtig.**

![grafik](https://github.com/user-attachments/assets/9d9990c0-4e69-480c-97bf-016a90edfd3f)

### 3. Vom Commit zum Pull
**Während des Arbeiten am Branches, empfiehlt es sich regelmäßig und in Sinvollen Abschnitten, den Fortschritt zu commiten und auch unter dem Issue zu teilen. Hierbei auch auf sinvolle Titel und Beschreibungen achten. Sobald man fertig mit dem Issue/s ist und die Arbeit zufriedenstellend ist, erstellt man einen Pull-Request.** 

![grafik](https://github.com/user-attachments/assets/d5829028-fc58-49aa-a12a-9710adc07ed5)

**Auch bei diesem auf einen sinvollen Titel, belabelung, Milestonezuweisung zu achten. In der Beschreibung sollten die Issues auch referenziert werden mit "fixes #xx", wo xx die Issue Zahl ist. Auch darauf achten, sich im Pull-Request zu assignen. Bitte auch immer Bilder und andere Medien hochladen, die den erreichten Fortschritt zeigen. Dann einfach 2 Reviewers requesten und Warten.**

### 4. Nachbearbeitung
**Im nachgang kann es sein, das Fehler im Pull-Request gefunden werden und dann beschrochen werden. Diese müssen dann auf nachfrage auch gelöst werden. Im schlimmsten Fall, wird das gesamte Pull-Request verworfen.**
