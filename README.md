# TokBench

Mesure combien de **tokens par seconde** ton PC Windows peut générer avec une IA locale, et dit quelle taille d'IA il peut héberger.

- Site : https://newsacces.github.io/tokbench/
- Télécharger : [TokBench-Setup-2.3.4.exe](https://github.com/NewsAcces/tokbench/releases/download/v2.3.4/TokBench-Setup-2.3.4.exe) (62 Mo, Windows 10 ou 11, 64 bits)
- Sans installation : [TokBench-2.3.4-portable.zip](https://github.com/NewsAcces/tokbench/releases/download/v2.3.4/TokBench-2.3.4-portable.zip) (51 Mo) : décompresse, puis lance `TokBench\TokBench.exe`

## Vérifier le fichier

L'installateur n'est pas signé numériquement : Windows peut afficher « Windows a protégé votre PC ». Avant de cliquer sur « Exécuter quand même », vérifie dans PowerShell :

```powershell
Get-FileHash TokBench-Setup-2.3.4.exe
```

Les empreintes SHA-256 doivent être :

```
TokBench-Setup-2.3.4.exe     FE48DF7D8D9227787643EEBFBB82840D1E5C1D62793A74714EAB7F7AF44EC61E
TokBench-2.3.4-portable.zip  6594E6860A1979DBDD4E467B36B9E101F6552E7990DABB29FDEB1EBDB4305C6F
```

## « Image incorrecte » ?

Si la fenêtre parle de `ggml-base.dll` ou d'un autre fichier du dossier `data\llama`, avec le code 0xc0e90002 : c'est la protection « Contrôle intelligent des applications » de Windows 11 qui bloque llama.cpp, car il n'est pas signé numériquement. Depuis la 2.3.3, TokBench ne reste plus figé derrière cette fenêtre : il essaie le moteur processeur, et sinon il l'explique. Le désactiver (Sécurité Windows > Contrôle des applications et du navigateur) ou non est ton choix.

Sinon, installe la dernière version par-dessus (tes résultats sont gardés), ou prends la version portable.

## Sécurité

- Aucun droit administrateur pour installer ou utiliser TokBench.
- Le moteur llama.cpp et l'outil de température LibreHardwareMonitor viennent de leurs pages GitHub officielles, les modèles de Hugging Face, en HTTPS ; chaque fichier est contrôlé par son empreinte SHA-256.
- Le serveur de test n'écoute que sur 127.0.0.1. Le serveur de capteurs est protégé par un mot de passe aléatoire.
- Le moteur llama.cpp n'est pas signé numériquement : avec le Contrôle intelligent des applications de Windows 11 actif, il peut être bloqué.
- Aucune donnée envoyée : les résultats restent sur ton PC.
