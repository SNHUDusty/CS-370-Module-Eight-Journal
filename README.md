# CS-370-Module-Eight-Journal

What code were you given, and what did you create?

For this project, I was provided with the TreasureMaze environment class, the GameExperience replay memory class, a neural network model builder, and several helper functions for gameplay and validation. The provided code defined the maze structure, reward system, action space, and neural network architecture. My primary contribution was implementing the deep Q-learning algorithm inside the qtrain() function. I wrote the epsilon-greedy action selection logic, integrated experience replay, applied the Bellman equation to update Q-values, trained the neural network using batch data, tracked win rates, decayed exploration over time, and validated performance using the completion check. In short, I developed the reinforcement learning training loop that enabled the pirate agent to learn the optimal path to the treasure.

What do computer scientists do and why does it matter?

Computer scientists design algorithms, data structures, and intelligent systems that solve complex real-world problems efficiently and reliably. In this project, I applied reinforcement learning to train an autonomous agent to make decisions based on experience and rewards. This work reflects how computer scientists build systems used in robotics, automation, recommendation engines, navigation systems, and artificial intelligence applications. The field matters because these systems increasingly influence daily life, from transportation and healthcare to finance and security. By developing efficient and responsible algorithms, computer scientists drive innovation and enable scalable, intelligent solutions across industries.

How do I approach a problem as a computer scientist?

I approach problems systematically by first understanding the system architecture and constraints, then breaking the problem into smaller components. In this project, I analyzed the environment, reward structure, and action space before implementing the learning algorithm. I applied theoretical concepts such as the Bellman equation and epsilon-greedy exploration, tested iteratively, monitored performance metrics like win rate, and adjusted hyperparameters to improve convergence. This structured, iterative refinement process—analyze, implement, test, optimize—mirrors how computer scientists tackle complex computational challenges.

What are my ethical responsibilities to the end user and the organization?

As a developer of intelligent systems, I am responsible for ensuring reliability, fairness, and transparency. Even in a game environment, reward design influences behavior, and poorly designed systems can produce unintended or harmful outcomes. My ethical responsibilities include validating that systems perform consistently, avoiding misleading results, protecting data integrity, and designing algorithms that align with intended goals. In real-world applications, reinforcement learning systems can impact safety, privacy, and decision-making, so developers must prioritize responsible AI practices that protect both users and organizational interests.
