2023 Machine Learning Homework at [RAF](https://raf.edu.rs/)

1. **Collect human demonstrations** by running `record.py` and manually controlling the agent in a MiniGrid environment to generate observation–action pairs.
2. **Store dataset samples** as NumPy arrays (`observations.npy`, `actions.npy`) representing visual states and corresponding discrete actions.
3. **Train a convolutional neural network** with `training.py` to imitate human behavior using supervised learning (behavior cloning).
4. **Evaluate the trained policy** with `test.py` to measure mean episode reward and action frequency across multiple runs.

Run  
`python record.py` to record data  
`python training.py` to train the model  
`python test.py` to evaluate performance
