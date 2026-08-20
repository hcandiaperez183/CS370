# CS370
Students will explore advanced topics in Computer Science through analysis of authentic scenarios. Students will analyze the role of ethics in current trends within the field as well as apply fundamental concepts of the field to solve complex problems in new ways.


Briefly explain the work that you did on this project: What code were you given? What code did you create yourself?
- For this project, I was given starter code for a treasure hunt game in which a pirate acts as an intelligent agent that needs to find the treasure in a maze. The provided code included the TreasureMaze and GameExperience classes, which handled the game environment and experience replay. I was also given helper functions for displaying the maze, playing a game, checking whether the agent could successfully complete the maze, and building the neural network model. The neural network used multiple dense layers with PReLU activation and was trained using the Adam optimizer and mean squared error loss.
  My main task was to complete the qtrain() function and implement the deep Q-learning algorithm. I created the code that allowed the pirate to choose between exploration and exploitation, take actions based on valid moves, store its experiences, train the neural network, track wins and losses, update the target network, and adjust the exploration rate over time. I also used the provided completion_check() function to make sure that the model did more than simply win a few games by chance. My trained model reached a 100% win rate at epoch 582 and successfully passed the completion check, meaning it was able to find the treasure from the required starting positions.


Connect your learning from throughout this course to the larger field of computer science:

What do computer scientists do and why does it matter?
- Computer scientists use computational thinking to solve problems, develop software, analyze data, and create systems that can perform tasks more efficiently or intelligently. This project demonstrated one example of computer science through reinforcement learning, where an agent learns from its experiences instead of being explicitly programmed with every step it should take. Computer science matters because these concepts can be applied to many different areas, including artificial intelligence, healthcare, business, cybersecurity, robotics, and scientific research.

How do I approach a problem as a computer scientist?
- I approach problems by breaking them down into smaller components, understanding the tools and information that are already available, and then developing and testing a solution. In this project, I first needed to understand how the maze environment, actions, rewards, and experience replay worked before completing the Q-learning algorithm. I also had to evaluate the results rather than assuming that a high win rate automatically meant the problem was solved. Using the completion_check() function helped verify that the solution worked consistently from different starting points. This showed me the importance of testing and validating a solution instead of relying on a single successful event.

What are my ethical responsibilities to the end user and the organization?
- As a computer scientist, I have a responsibility to create systems that are reliable, secure, fair, and appropriate for their intended use. I should consider how a system could affect its users and make sure that I am not introducing unnecessary risks or misleading users about what the system can do. When working with artificial intelligence and machine learning, this is especially important because a model can produce incorrect or unexpected results even when it performs well during testing.
  I also have a responsibility to the organization I work for by protecting its data and resources, following applicable policies and laws, and being honest about the limitations of my work. The pirate project reinforced the idea that successfully training a model is only part of the process. A responsible computer scientist should also test the system, understand its limitations, and verify that it performs reliably before considering it complete.


