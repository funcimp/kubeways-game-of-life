# kubeways-game-of-life

Conway's game of life with stateful sets and operators


## Initial Thoughts

This project is an experiment in learning how to build Kubernetes operators in a ridiculous way.


My vision for this is that I should be able to declare various sizes of the game board, as well as initial conditions, and have the operator manage the state of the game over time.

What I don't know yet is how state reconciliations will work, and how to best represent the game board in a way that is efficient for both storage and computation.

My initial thought is to use a StatefulSet to give me a linear array of pods, representing the entire gameboard. Each pod will represent a cell in the game, and will be responsible for maintaining its own state (alive or dead).

The cell will be dead or alive based on the state of its neighboring cells. Since this is being done at the operator level, the pods themselves will agnostic to the game logic, and will simply report their state to the operator.

I also imagine that a web interface will be useful for visualizing the game board, and perhaps even allowing for user interaction to set initial conditions or modify the game state.

## Research

To build this, I will need to research the following topics:

- Kubernetes Operators: Understanding how to build and deploy operators using the Operator SDK or similar tools.
- StatefulSets: Learning how to use StatefulSets to manage stateful applications in Kubernetes.
- Custom Resource Definitions (CRDs): Creating custom resources to represent the game board and its state.
- Inter-Pod Communication: Figuring out how pods can communicate with each other to share their state.
- Web Interfaces: Building a simple web interface to visualize the game board.