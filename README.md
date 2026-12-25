# SOC Analyst – Triage et investigation

## Présentation

Simulation pratique d'une activité d'analyste SOC réalisée sur **TryHackMe – SOC Simulator (Phishing Unfolding)**.

L'objectif était de traiter une file d'alertes de sécurité dans un environnement de supervision, de qualifier les événements, d'analyser les éléments disponibles et de documenter les conclusions dans des rapports d'incident.

## Résultats

| Indicateur | Résultat |
|---|---:|
| Alertes traitées | 25 |
| True Positives (TP) | 15 |
| False Positives (FP) | 10 |
| Précision de classification annoncée par la plateforme | 100 % |

**SIEM utilisé : Elastic.**

## Activités réalisées

- **Triage des alertes :** qualification des alertes en True Positive ou False Positive et décision d'escalade.
- **Analyse de phishing :** examen des expéditeurs, objets, pièces jointes, URL et indices d'ingénierie sociale (urgence, peur et incitation à l'action).
- **Analyse d'exécution de processus :** étude des processus, des relations parent-enfant, des lignes de commande, des comptes utilisateurs et des hôtes concernés.
- **Investigation Windows et PowerShell :** analyse d'activités suspectes, de scripts et de commandes système.
- **Analyse réseau et DNS :** examen de domaines suspects et de requêtes DNS pouvant indiquer une communication C2 ou une exfiltration.
- **Corrélation d'événements :** rapprochement d'alertes liées afin de replacer les événements dans une séquence d'activité cohérente.
- **Reporting :** rédaction de rapports comprenant les éléments observés, les indicateurs, la justification du verdict, la décision d'escalade et les recommandations.

## Exemple d'investigation

Une investigation a porté sur une activité suspecte impliquant un poste Windows et un partage réseau contenant des données financières.

Les événements analysés ont permis de reconstituer la séquence suivante :

1. Reconnaissance Active Directory avec le script PowerView.
2. Connexion à un partage réseau de données financières.
3. Copie récursive de fichiers avec Robocopy vers un répertoire local de préparation.
4. Déconnexion du lecteur réseau.
5. Requêtes DNS contenant des données encodées vers un domaine suspect, compatibles avec une tentative d'exfiltration DNS.

Cette analyse a notamment permis de travailler sur la corrélation entre plusieurs alertes, plutôt que de considérer chaque événement isolément.

## Compétences mises en pratique

- Triage et qualification d'alertes SOC
- Analyse de phishing
- Analyse d'exécution de processus Windows
- Investigation PowerShell
- Analyse DNS et identification d'IOC
- Corrélation d'événements
- Évaluation du besoin d'escalade
- Rédaction de rapports d'incident

## Environnement

- **Plateforme :** TryHackMe
- **Module :** SOC Simulator – Phishing Unfolding
- **SIEM :** Elastic

## Périmètre

Ce dépôt présente un exercice de formation réalisé dans un environnement de laboratoire TryHackMe. Il illustre une mise en pratique de tâches de triage et d'investigation SOC et ne constitue pas une expérience professionnelle en centre opérationnel de sécurité.
