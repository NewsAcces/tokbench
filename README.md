# TokBench

Mesure combien de **tokens par seconde** ton PC Windows peut générer avec une IA locale, et dit quelle taille d'IA il peut héberger.

- Site : https://newsacces.github.io/tokbench/
- Télécharger : [TokBench-Setup-2.3.1.exe](https://github.com/NewsAcces/tokbench/releases/download/v2.3.1/TokBench-Setup-2.3.1.exe) (62 Mo, Windows 10 ou 11, 64 bits)

## Vérifier le fichier

L'installateur n'est pas signé numériquement : Windows peut afficher « Windows a protégé votre PC ». Avant de cliquer sur « Exécuter quand même », vérifie dans PowerShell :

```powershell
Get-FileHash TokBench-Setup-2.3.1.exe
```

L'empreinte SHA-256 doit être :

```
206361010A22871CA80636AC4A461186FAEAD79696D781C617A0F70E4AB339F2
```

## Sécurité

- Aucun droit administrateur pour installer ou utiliser TokBench.
- Le moteur llama.cpp et l'outil de température LibreHardwareMonitor viennent de leurs pages GitHub officielles, les modèles de Hugging Face, en HTTPS ; chaque fichier est contrôlé par son empreinte SHA-256.
- Le serveur de test n'écoute que sur 127.0.0.1. Le serveur de capteurs est protégé par un mot de passe aléatoire.
- Aucune donnée envoyée : les résultats restent sur ton PC.
