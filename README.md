# TokBench

Mesure combien de **tokens par seconde** ton PC Windows peut générer avec une IA locale, et dit quelle taille d'IA il peut héberger.

- Site : https://newsacces.github.io/tokbench/
- Télécharger : [TokBench-Setup-2.3.2.exe](https://github.com/NewsAcces/tokbench/releases/download/v2.3.2/TokBench-Setup-2.3.2.exe) (62 Mo, Windows 10 ou 11, 64 bits)
- Sans installation : [TokBench-2.3.2-portable.zip](https://github.com/NewsAcces/tokbench/releases/download/v2.3.2/TokBench-2.3.2-portable.zip) (51 Mo) : décompresse, puis lance `TokBench\TokBench.exe`

## Vérifier le fichier

L'installateur n'est pas signé numériquement : Windows peut afficher « Windows a protégé votre PC ». Avant de cliquer sur « Exécuter quand même », vérifie dans PowerShell :

```powershell
Get-FileHash TokBench-Setup-2.3.2.exe
```

Les empreintes SHA-256 doivent être :

```
TokBench-Setup-2.3.2.exe     74C3AA2BBC70EBB25D2F89BCC149B27A3F0E042B3A576EE86D85430084140AD2
TokBench-2.3.2-portable.zip  A9A0E9FC3CDB2BC3B77E590609D7EFA39791221E2E77D4A750E6EDF73BEBD166
```

## « Image incorrecte » ?

Les versions 2.3.1 et plus anciennes pouvaient afficher cette erreur de Windows sur certains PC. La 2.3.2 est installée autrement pour l'éviter : installe-la par-dessus, tes résultats sont gardés. Si l'erreur revient, prends la version portable.

## Sécurité

- Aucun droit administrateur pour installer ou utiliser TokBench.
- Le moteur llama.cpp et l'outil de température LibreHardwareMonitor viennent de leurs pages GitHub officielles, les modèles de Hugging Face, en HTTPS ; chaque fichier est contrôlé par son empreinte SHA-256.
- Le serveur de test n'écoute que sur 127.0.0.1. Le serveur de capteurs est protégé par un mot de passe aléatoire.
- Aucune donnée envoyée : les résultats restent sur ton PC.
