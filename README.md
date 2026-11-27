<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:070A10,55:0B2A33,100:0FB5A0&text=Capture%20the%20Flag&fontColor=E8F3F1&fontSize=46&fontAlignY=36&desc=Nav2%20%C2%B7%20A%2A%20et%20Dijkstra%20%C2%B7%20Arbres%20de%20comportement&descAlignY=57&descSize=17&animation=fadeIn" alt="Capture the Flag : Nav2 · A* et Dijkstra · Arbres de comportement" width="100%" />

<p>
  <img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2 Humble" />
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Nav2-navigation-0B7285?style=flat-square" alt="Nav2 navigation" />
  <img src="https://img.shields.io/badge/SLAM-slam__toolbox-0B7285?style=flat-square" alt="SLAM slam_toolbox" />
</p>

<p><b><a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/">Portfolio</a> · <a href="https://github.com/lacinasidibe114-sudo">Tous mes projets</a></b></p>

</div>

## En bref

Workspace de préparation d'une **compétition « Capture the Flag »** pour robots mobiles autonomes. Le robot doit se localiser sur une carte connue, planifier ses trajets, éviter les obstacles et s'arrêter de lui-même en cas de danger.

On y trouve à la fois la **stack Nav2 configurée et personnalisée** (arbres de comportement, planificateur, lisseur) et des **planificateurs A\* et Dijkstra écrits de zéro** pour comprendre ce que Nav2 fait sous le capot.

## Points clés

- Stratégie de localisation argumentée : **AMCL sur carte connue** plutôt qu'un SLAM permanent (voir [`CFLAG_STRATEGIE.md`](CFLAG_STRATEGIE.md)).
- Trois arbres de comportement Nav2 progressifs : navigation simple, avec replanification, puis avec replanification et récupération.
- Planificateurs **A\*** et **Dijkstra** maison, sur grille d'occupation et sur costmap, qui publient le chemin (`/a_star/path`) et les cellules explorées (`/a_star/visited_map`).
- Nœud **`safety_stop`** à trois états (LIBRE → ALERTE à 0,8 m → DANGER à 0,5 m) qui verrouille `twist_mux`.
- Cartes de trois environnements : `competition`, `isaac_house` et `small_house`.
- Notes de veille rédigées pendant le projet : QoS, planification de chemin et de mouvement, migration Humble → Jazzy.

## Architecture

```mermaid
flowchart TB
    MAP[("Carte<br/>competition / isaac_house")] --> AMCL["AMCL<br/>localisation"]
    SCAN(["/scan"]) --> AMCL
    SCAN --> SAFE["safety_stop<br/>LIBRE · ALERTE · DANGER"]
    GOAL(["Objectif<br/>envoi_goal.py"]) --> BT["bt_navigator<br/>arbre replan + recovery"]
    AMCL --> BT
    BT --> PLAN["planner_server<br/>A* / Dijkstra"]
    PLAN --> SMOOTH["smoother_server"]
    SMOOTH --> CTRL["controller_server"]
    CTRL --> MUX{{twist_mux}}
    SAFE -. verrou .-> MUX
    JOY["Manette"] --> MUX
    MUX --> ROBOT["Robot"]
```

## Packages

| Package | Contenu |
|---|---|
| `robot_navigation` | Configuration Nav2 (planner, controller, smoother, behavior server, BT navigator), 3 arbres de comportement XML, `planner_astar_smoother.launch.py`, `envoi_goal.py` |
| `robot_planning` | `a_star_planner.py`, `dijkstra_planner.py` et leurs variantes costmap |
| `robot_mapping` | SLAM (`slam.launch.py`), localisation AMCL (`gobal.launch.py`, `gobal_isaac.launch.py`), cartes |
| `robot_utils` | `safety_stop` : arrêt de sécurité LiDAR à zones |
| `controller` | Téléopération manette, `twist_mux` (topics + verrous), `twist_relay` |
| `learn` · `cpp_learn` · `msg_pkg` | Exercices ROS 2 : publishers, services, actions, cycle de vie, QoS, caméra, liaison série |

## Démarrage rapide

```bash
git clone https://github.com/lacinasidibe114-sudo/training.git ~/ctf_ws
cd ~/ctf_ws
rosdep install --from-paths src -y --ignore-src
colcon build && source install/setup.bash

# Localisation sur la carte de compétition
ros2 launch robot_mapping gobal.launch.py

# Stack Nav2 personnalisée (A* + lisseur + arbre de comportement)
ros2 launch robot_navigation planner_astar_smoother.launch.py

# Planificateur A* maison et arrêt de sécurité
ros2 run robot_planning a_star_planner_costmap.py
ros2 run robot_utils safety_stop.py
```

## Documentation

| Fichier | Sujet |
|---|---|
| [`CFLAG_STRATEGIE.md`](CFLAG_STRATEGIE.md) | Stratégie de compétition : AMCL, YOLO et LiDAR |
| [`PATH_PLANNING_VS_MOTION_PLANNING.md`](PATH_PLANNING_VS_MOTION_PLANNING.md) | Différences entre planification de chemin et de mouvement |
| [`QOS.md`](QOS.md) | Profils QoS ROS 2 et cas d'usage |
| [`jazzy.md`](jazzy.md) | Migration ROS 2 Humble → Jazzy (Gazebo Fortress → Harmonic) |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:0FB5A0,45:0B2A33,100:070A10" width="100%" alt="" />

<sub><b>Lacina Sidibé</b> · Élève-ingénieur Robotique &amp; IA · <a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/">Portfolio</a> · en recherche de PFE 2027</sub>

</div>
