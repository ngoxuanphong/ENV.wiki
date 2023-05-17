##  FUNCTION
Please refer to Wiki for more details.

    * Agent(state, agent_data):
        input: state, data
        output: action(int), data
    * getValidActions(state): 
        input: state(np.float64)
        output: np.array valid action in turn of Environment
    * getReward(state):
        input: state(np.float64)
        output: -1, 0, 1
    * getActionSize():
        input: None
        output: int, count of array action size of Env
    * getStateSize():
        input: None
        output: int, count of array state size of Env