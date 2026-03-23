# physical_ia
introductory work to physycal IA -> RL with rl_games
documentation:
Franka Family:
<img width="1292" height="692" alt="image" src="https://github.com/user-attachments/assets/fb973f3e-a236-4602-a002-fe1e046ca0e8" />
H1_Unitree:
<img width="1292" height="692" alt="image" src="https://github.com/user-attachments/assets/fdf79658-918f-426a-b676-8ffbd6c6fb52" />

General:
https://isaac-sim.github.io/IsaacLab/main/source/overview/reinforcement-learning/index.html
https://isaac-sim.github.io/IsaacLab/main/source/tutorials/03_envs/modify_direct_rl_env.html
https://isaac-sim.github.io/IsaacLab/main/source/overview/reinforcement-learning/rl_existing_scripts.html
https://docs.isaacsim.omniverse.nvidia.com/latest/isaac_lab_tutorials/index.html

'Normal_h1':

https://docs.isaacsim.omniverse.nvidia.com/latest/_images/tutorial_lab_h1_walk_demo.gif

Hi en accion:
![hi_zombie](https://github.com/user-attachments/assets/4b6c26df-a68a-4b6f-87ad-53111a456301)

Descriptive video:

https://youtu.be/tN-1ZCdNaA0

Import Robots(and USD in general:

https://docs.isaacsim.omniverse.nvidia.com/latest/importer_exporter/ext_isaacsim_asset_importer_urdf.html



Key changes to the PPO conf:

https://arxiv.org/pdf/1707.06347

https://youtu.be/FweFpJshY8A #zombie_H1

learning_rate: 0.0003    # rapidez
clip_value: 0.2          # cambia la epsilon en la ecuacion https://spinningup.openai.com/en/latest/algorithms/ppo.html#relevant-papers
batch_size: 4096         # Experiencias en cada update 
gamma: 0.99              # Es un factor de descuento para los siguientes recompesnas
entropy_coef: 0.001      # Cuanta "exploration" se encourage

<img width="890" height="563" alt="image" src="https://github.com/user-attachments/assets/9ac48bce-bee0-47e5-924a-37284357707d" />
