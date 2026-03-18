# **Aram Win-Rate Classifier**



### **Purpose**

The purpose of this file is to create a machine learning algorithm that can, given a list of: players, champions, and a server, can predict whether a team composition and its players will win a game. The optimal use of this program is during Champion selection because this program does not take into account the enemy team. Due to issues explained further in, the model used for this project is linear regression, however more extensive testing needs to be conducted in larger data sets. The reason testing is sparse as of now, is due to the rate limit imposed by Riot Games which makes obtaining data a little difficult. 



### **Installation**

This program requires a number of Python Packages in order to function without any additional input. These packages include: requests, numpy, pandas, sklearn, and random. Begin by going to https://www.python.org/downloads/ and following the instructions to install Python. Then go into the command terminal and type pip install <package name>.



### **Usage**

As mentioned earlier, the optimal time to use this program is in champion selection in the Howling Abyss game mode. The idea is that one can use this to determine which team composition or which player on which ever champ can yield a higher win rate. This Program CAN NOT be used to generate a team comp, only optimize it. When you run the program, it will generate a win-rate% associated with your picks and the idea is that you can run it to test the difference in win-rate % between 2 champions selected for a player.





### **Contributing**

Because this a personal project, the only things I want contribution on are bug reports or better methods for prediction. The current problems are thus: 

* The model has no way to account for duplicate matches(Players may share a match in their history and as a result, that match will be listed twice affecting the data) 
* The high cardinality of the players field makes targeting encoding the only viable option as OHE with the *min\_freq* argument generate errors 
* Linear regression is optimal, however more testing needs to be conducted on the other machine learning models 
* The rate limit riot imposes is still in place making testing difficult. 

In time I hope to solve these problems one by one, but for now they exist as they are.



### **License**

I don't know what to put here. The data is from Riot's APIs and as such is subject to Riot's licensing and terms and conditions.



### **Support/Contact**

If you have any questions about this, feel free tor each out to me directly at yousufaqeel7@gmail.com. If, for some reason, this program blows up, I will change that contact address later.



### **Acknowledgements/ Credits**

I would like to thanks me/myself/I for creating this program and Laurelwreath's ARAM Smolder gameplay for birthing the concept of this classifier in my mind.


