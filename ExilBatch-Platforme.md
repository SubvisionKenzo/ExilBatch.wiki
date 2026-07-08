**Bienvenue dans la documentation d'ExilBatch**


1. **            – Qu’est‑ce qu’ExilBatch ?**
            ExilBatch est un projet créé dans le but de permettre aux utilisateurs de
            développer leurs applications, d’exécuter du
            code et de compresser leurs projets sans passer par une compilation complexe.
            ExilBatch offre la possibilité d’utiliser son propre langage ou sont environnement,
            ainsi que des ressources intégrées telles que des fichiers .exe, des scripts
            ou d’autres formats.

            ExilBatch est avant tout un interpréteur capable d’exécuter du code.
            Il a été conçu et développé à l’aide de plusieurs langages de programmation,
            notamment Batch, PowerShell, XML et VBS.

            Il permet d’exécuter vos projets dans un format unique appelé ECB.

<img width="1187" height="795" alt="Capture d’écran 2026-07-08 162927" src="https://github.com/user-attachments/assets/46f31461-dd3c-4b23-8ffb-eb1592133c3a" />

2. **– Comment fonctionne ExilBatch ?**


            ExilBatch peut accepter des langages classiques et peut également vous assister
            dans le développement grâce à ses ressources intégrées et à son propre langage
            de programmation.
        

3. **– C’est quoi un fichier .ECB ?**


            Les fichiers .ECB (Executable Compressor Brute) sont un format exécutable
            utilisé par ExilBatch pour simplifier la création et l’exécution de projets.

            Ils fonctionnent de manière similaire aux exécutables Windows (PE), mais sont
            plus simples à créer et plus accessibles.

            Pour créer un fichier ECB, vous devez :
            préparer un dossier contenant vos fichiers (Java, EXE, Batch, PowerShell, etc.)
            compiler le projet avec ExilBatch ou créer un fichier .zip contenant tout le contenu
            placer à la racine un fichier principal, celui qui sera exécuté en premier
            Lors de l’exécution, le compilateur recherche automatiquement le fichier dont le nom commence
            par la lettre la plus proche de A, sauf si vous nommez explicitement le fichier principal.

            Un fichier .ECB peut également contenir des ressources comme des images .png, du code, des sons, etc.
            Dans le panneau de contrôle d’ExilBatch, vous pouvez configurer plusieurs options, comme :

            - exécuter les programmes en tant qu’administrateur

            - activer ou non l’UAC (User Account Control)

            - gérer les permissions d’exécution

4. **            Quelle sont les syntaxes d'ExilBatch ?**

            ExilBatch a plusieur sintax mais c'est syntaxes principales sont :

            >> WebClient.exe /download "url" "Output"
            >> WebClient.exe /download_page "url" "destination"
            >> WebClient.exe /exists "url"
            >> WebClient.exe /json "url"
            >> WebClient.exe /progress "url" "destination"

            >> scan.exe /scan "file" /arg "arg" [/show]

            >> AESTool.exe : (AESTool.exe/AESTool) (/Encrypt /Decrypt) ("file.txt") ("file.txt.lock") (key)

            >> notif.bat "Notification name" "title"

            >> run.bat "C\..." "file_name"

            >> use.bat LIB="" FUNC="" ARG="" OUT="" MOV="" // LIB = POWERSHELL.. - FUNC = $form.(...)
            ARG = $id/1.. - OUT = file.txt.. - (Optional) MOV = C:\..
        

5. **-Présentation d'une syntaxe !**


            use.bat LIB="" FUNC="" ARG="" OUT="" MOV=""
            Fonctionnement

            use.bat est un fichier qui se charge d’interpréter 5 commandes :

            LIB=""
            FUNC=""
            ARG=""
            OUT=""
            MOV=""
            Description des arguments

            LIB=""
            L’argument LIB est utilisé pour préciser le langage de programmation ou la bibliothèque à utiliser
            (exemples : Java, Python, PowerShell, etc.).

            FUNC=""
            L’argument FUNC sert à préciser la fonction (la commande) à exécuter dans ExilBatch.
            Les commandes commencent toujours par $form. (la fonction).

            Pourquoi $form. au début ?
            Cela permet d’indiquer clairement que toutes les fonctions appartiennent au même format, et facilite leur repérage dans l’éditeur de code    (moderne ou legacy) via l’outil ToolCode.

            ARG=""
            L’argument ARG sert à préciser les éléments qui composent le script.

            Exemple :

            use.bat LIB="POWERSHELL" FUNC="$form.File.Copy" ARG="C:\fichier.txt C:\dossier"

            L’interpréteur use.bat va :

            Vérifier dans son dictionnaire si la commande existe
            Trouver à quoi elle correspond

**            Par exemple :**

            $form.File.Copy = Copy-Item _1_ -Destination _2_

            Avec les arguments :

            ARG="C:\fichier.txt C:\dossier"

            Cela donnera :

            Copy-Item C:\fichier.txt -Destination C:\dossier

            OUT=""
            L’argument OUT sert à préciser le fichier de sortie.

            Exemple :

            OUT="test.ps1"

            (.ps1 correspond à l’extension du fichier PowerShell)

            MOV="" (optionnel)
            L’argument MOV est optionnel.
            Il sert à :

            définir le dossier de sortie du fichier
            ou combiner plusieurs scripts
            Résumé

            use.bat agit comme un interpréteur qui :

            lit une commande structurée
            la traduit selon un dictionnaire interne
            génère un script dans le langage choisi
            sauvegarde le résultat dans un fichier !
        

SubvisionKenzo (c) copyright 2026
