<p align="center">
  <img src="docs/media/bumperbot.gif" alt="Le Bumperbot en 3D, assemblé à partir des maillages STL de ce dépôt ; à mi-tour apparaissent les repères TF base_link et des roues" width="100%">
</p>

<p align="center">
  <img alt="ROS 2" src="https://img.shields.io/badge/ROS%202-Humble%20%7C%20Jazzy-22314E?logo=ros&logoColor=white">
  <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-velocity-f472b6">
  <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-Sim%20%2F%20Ignition-f58113">
  <img alt="Python" src="https://img.shields.io/badge/Python-rclpy-3776AB?logo=python&logoColor=white">
  <img alt="Licence Apache 2.0" src="https://img.shields.io/badge/licence-Apache%202.0-22c55e">
</p>

# Bumperbot : mon robot différentiel sous ROS 2, du modèle aux roues

Ce dépôt est mon carnet de bord du cours **Self Driving and ROS 2 – Learn by Doing! Odometry & Control**
d'Antonio Brandi. J'y construis pas à pas le Bumperbot, un petit robot à deux roues motrices et deux billes
porteuses : d'abord sa description URDF, puis sa simulation dans Gazebo, et enfin le nœud qui transforme une
consigne de vitesse en vitesses de roues.

J'aime ce projet parce qu'il oblige à tout relier : un fichier Xacro, un contrôleur ros2_control, une matrice
2 × 2 et une manette finissent par faire avancer un robot. C'est aussi la base sur laquelle je compte déployer
plus tard mon contrôleur flou optimisé par PSO ([voir le projet](https://github.com/Vantablack04/fuzzy-pso-person-following)).

> L'animation ci-dessus est un rendu three.js des maillages STL de `bumperbot_description`, assemblés avec les
> transformations de `bumperbot.urdf.xacro`. À mi-tour, les repères TF apparaissent, comme dans RViz.

## Où j'en suis

- [x] Premiers nœuds ROS 2 en Python : publisher, subscriber, paramètres, turtlesim
- [x] Description complète du robot en URDF/Xacro, visualisation dans RViz
- [x] Simulation dans Gazebo Sim (Jazzy) ou Ignition Gazebo (Humble), détectée automatiquement
- [x] ros2_control : interface de commande en vitesse sur les deux roues
- [x] Contrôleur cinématique : de (v, ω) aux vitesses des roues
- [x] Téléopération à la manette
- [ ] Version C++ du contrôleur et exemples C++
- [ ] Odométrie, fusion de capteurs et filtre de Kalman (suite du cours)

## Les paquets

| Paquet | Rôle |
|---|---|
| [`bumperbot_description`](src/bumperbot_description) | Modèle URDF/Xacro, 7 maillages STL, configuration RViz, lancements `display` (RViz) et `gazebo` (simulation) |
| [`bumperbot_controller`](src/bumperbot_controller) | Configuration ros2_control, nœud `simple_controller.py`, lancements `controller` et `joystick_teleop` |
| [`bumperbot_py_examples`](src/bumperbot_py_examples) | Mes premiers nœuds : `simple_publisher`, `simple_subscriber`, `simple_parameter`, `simple_turtlesim_kinematics` |
| [`bumperbot_cpp_examples`](src/bumperbot_cpp_examples) | Emplacement prévu pour les exemples C++ (encore vide) |

## Comment une consigne devient un mouvement

```mermaid
flowchart LR
  J["Manette<br/>joy_node"] --> T["joy_teleop"]
  T -- "/bumperbot_controller/cmd_vel<br/>TwistStamped" --> C["simple_controller.py<br/>modèle différentiel"]
  C -- "/simple_velocity_controller/commands<br/>Float64MultiArray" --> M["controller_manager<br/>JointGroupVelocityController"]
  M <--> G["Gazebo<br/>gz_ros2_control"]
  M -- "/joint_states<br/>joint_state_broadcaster" --> R["robot_state_publisher"]
  R -- "/tf" --> V["RViz"]
```

Le cœur du contrôleur tient en une matrice. Pour un robot différentiel de rayon de roue $r$ et d'entraxe $d$,
la vitesse linéaire $v$ et la vitesse angulaire $\omega$ dépendent des vitesses des roues droite et gauche :

$$
\begin{bmatrix} v \\ \omega \end{bmatrix} =
\begin{bmatrix} \frac{r}{2} & \frac{r}{2} \\ \frac{r}{d} & -\frac{r}{d} \end{bmatrix}
\begin{bmatrix} \dot\phi_R \\ \dot\phi_L \end{bmatrix}
$$

`simple_controller.py` inverse cette matrice à chaque message reçu pour obtenir $\dot\phi_R$ et $\dot\phi_L$, avec
$r = 0{,}033$ m et $d = 0{,}17$ m par défaut (paramètres `wheel_radius` et `wheel_separation`).

## Lancer le projet

Prérequis : ROS 2 Humble ou Jazzy, et `colcon`.

```bash
git clone https://github.com/Vantablack04/training_udemy.git ~/bumperbot_ws
cd ~/bumperbot_ws
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```

Visualiser le modèle dans RViz :

```bash
ros2 launch bumperbot_description display.launch.py
```

Simuler le robot et le piloter (un terminal par commande) :

```bash
ros2 launch bumperbot_description gazebo.launch.py
```

```bash
ros2 launch bumperbot_controller controller.launch.py
```

```bash
ros2 launch bumperbot_controller joystick_teleop.launch.py
```

À la manette, maintenir le bouton 5 (en général RB), puis utiliser le stick gauche pour avancer et le stick
droit pour tourner. Sans manette, une consigne à la main suffit :

```bash
ros2 topic pub -r 10 /bumperbot_controller/cmd_vel geometry_msgs/msg/TwistStamped "{twist: {linear: {x: 0.1}, angular: {z: 0.5}}}"
```

**Bon à savoir.** `controller.launch.py` accepte `use_python:=False` pour lancer une version C++ du contrôleur,
mais celle-ci n'est pas encore écrite : gardez la valeur par défaut.

## Crédits et licence

Ce travail suit le cours [*Self Driving and ROS 2 – Learn by Doing! Odometry & Control*](https://github.com/AntoBrandi/Self-Driving-and-ROS-2-Learn-by-Doing-Odometry-Control)
d'Antonio Brandi, dont viennent la structure du projet et les maillages du Bumperbot. Comme le matériel du cours,
ce dépôt est publié sous [licence Apache 2.0](LICENSE).

Fortune NGOMA, élève ingénieur en Robotique & Cobotique à l'UEMF ·
[Portfolio](https://vantablack04.github.io/portfolio/) ·
[LinkedIn](https://www.linkedin.com/in/fortune-ngoma-292124363)
