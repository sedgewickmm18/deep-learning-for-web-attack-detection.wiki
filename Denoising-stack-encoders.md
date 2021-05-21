# Reference: https://jisajournal.springeropen.com/articles/10.1186/s13174-019-0115-x#Sec21
# Features which can be considered for Denoising are 

    1. Method execution time. Attack behaviors can result in abnormal method execution times, e.g., SQL injection attacks may execute faster than normal database queries.
    2. User Principal Name (UPN). UPN is the name of a system user in an e-mail format, such as my_name@my_domain_name. When attackers log into the test application using fake user principal names, the machine learning system can use this feature to detect it.
    3. The number of characters of an argument, e.g., XSS attacks might input some abnormally large argument lengths.
    4. Number of domains, which is the number of domains found in the arguments. The arguments can be inserted with malicious URLs by attackers to redirect the client “victim” to access malicious web sources.
    5. Duplicate special characters. Many web browsers ignore and correct duplicated characters, so attackers can insert duplicated characters into requests to fool validators.
    6. N-gram. Feature vector was built using the n-gram [42] model. The original contents of the arguments and return values are filtered by Weka’s StringToWordVector tool (which converts plain word into a set of attributes representing word occurrence) and the results are then applied to make the feature vectors.


### # Denoising: 
1. Prevents the autoencoder from over-fitting. Our system must be able to generalize to cases that are not presented in the training set, rather than only memorizing the training data. Otherwise, our system would not work for unknown or new types of attacks. Denoising works by corrupting the original input with some form of noise. The autoencoder now needs to reconstruct the input from a corrupted version of it, which forces the hidden layer to capture the statistical dependencies between the inputs
2. implemented the corruption process by randomly setting 20% of the entries for each input to 0.
3. denoising autoencoder with three hidden layers
4. The hidden layer contains n/2, n/4, n/2 dimensions respectively
5. Relu was chosen as the non-linear activation function in the hidden layer.
6. Evaluation metrics: F1 score = 2*precision*recall/(precision+recall)
7. reconstruction error E. If E is larger than the learned threshold θ, it will be classified as attack request. If E is smaller than θ, it will be considered as a normal request. Threshold is Chosen with Max F-score. the reconstruction error is given by E=||x−X||2
8. The autoencoder was implemented using Keras 2.0 with a TensorFlow backend.
9. Various parameters (such as training data size, input feature dimension, and test coverage ratio) affect the performance of machine learning algorithms. More Features and more training data size improve the performance and F1 score.


# Functions which can be used for auto encoders: 
users--> can be replaced with logs coming from ip address/ Source.
movies--> these are the features/ Dimentions. 
ratings (1,2,3,4,5)--> This can be used for attack classification. /Target variable.

# 1: Observations in lines and features in columns for autoencoder.
#Converts training_set and test_set into list of lists.
````
def convert(data):
    new_data = []
    for id_users in range (1,nb_users+1):
        id_movies=data[data[:,0]==id_users][:,1]
        id_ratings=data[data[:,0]==id_users][:,2]
        ratings=np.zeros(nb_movies)
        ratings[id_movies-1]=id_ratings
        new_data.append(list(ratings))
    return new_data
training_set = convert(training_set)
test_set = convert(test_set)
````


# 2. #Tensors are arrays which contain elements of same datatype. Tensor is pytorch array.
#Torch tensors are the multidimensional matrix with single type. It accepts list of lists.
````
training_set=torch.FloatTensor(training_set)
test_set=torch.FloatTensor(test_set)
````
# 3. #Creating the architecture of Neural Network. Structure will change based on number of inputs/ Features/n. All traces from 1 source will be 1 vector representing multiple inputs. 
##############################
````
nb_movies=n
self.fc1 = nn.Linear(n, n/2)
self.fc2 = nn.Linear(n/2, n/4)
self.fc3 = nn.Linear(n/4, n/2)
self.fc4 = nn.Linear(n/2, n)
````
##############################
````
class SAE(nn.Module):
    def __init__(self, ):
        super(SAE,self).__init__()
        self.fc1 = nn.Linear(nb_movies, 20)
        self.fc2 = nn.Linear(20, 10)
        self.fc3 = nn.Linear(10, 20)
        self.fc4 = nn.Linear(20, nb_movies)
        self.activation = nn.Sigmoid()    # we need to use activation technique as Relu here. 
        #self.activation = nn.ReLU()

    def forward(self, x):
        x = self.activation(self.fc1(x))
        x = self.activation(self.fc2(x))
        x = self.activation(self.fc3(x))
        x = self.fc4(x)
        return x

sae = SAE()
criterion = nn.MSELoss()    #We need to consider F1 score and reconstruction error should be E=||x−X||2
optimizer = optim.RMSprop(sae.parameters(), lr = 0.01, weight_decay = 0.5)   #Need to check best value for learning rate and best optimizer between RMSpron and ADM. 
#optimizer = optim.Adm(sae.parameters(), lr = 0.01, weight_decay = 0.5)

````

# 4. #Training the SAE
````
nb_epoch = 200   # Need to check best epoch value.

for epoch in range (1, nb_epoch+1):
    train_loss = 0
    s= 0.
    for id_user in range(nb_users):
        input = Variable(training_set[id_user]).unsqueeze(0)    # This converts vector or 1 dimensional data to multidimensional matrix.
        target = input.clone()
        if torch.sum(target.data > 0) > 0:
            output = sae(input)
            target.require_grad = False
            output[target == 0] = 0
            loss = criterion(output, target)    # Here the reconstruction error should be E=||x−X||2
            mean_corrector = nb_movies/float(torch.sum(target.data > 0) + 1e-10)
            loss.backward()
            train_loss += np.sqrt(loss.data * mean_corrector)
            s += 1.
            optimizer.step()
    print("epoch: "+str(epoch)+" loss: "+str(train_loss/s))
````
# 5. Checking how can we introduce Denoising factor in Stack Auto Encoder (SAE)
Reference: https://www.jmlr.org/papers/volume11/vincent10a/vincent10a.pdf?source=post_page---------------------------